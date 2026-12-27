---
title: "How AI Weekly Turns a Week of Headlines Into One Report"
date: 2026-12-27 00:00:00 +01:00
permalink: /how-ai-weekly-works/
tags: [AI 🤖]
description: >-
  Follow three headlines about a library pilot through Python, Jev, Claude Opus and Claude Haiku to see how AI Weekly picks a story and how a reviewer catches a claim that goes too far.
excerpt: "Three headlines earn a library pilot a place in AI Weekly. Can any of them justify the word every?"
image: /assets/img/how-ai-weekly-works/editorial-desk.webp
lang: en
published: true
comments: false
ai_assisted: true
---

<link rel="stylesheet" href="{{ '/assets/css/how-ai-weekly-works.css' | relative_url }}">

Two libraries announce a trial of an AI search tool for next spring. The city gives the date. A tech site explains the search. The local paper asks librarians about privacy. By Sunday, the draft says **“Every library in the city already uses the AI tool.”**

I made up the libraries. The editorial problem is real. Three links might earn the story a place in [AI Weekly](/ai-news/). Which one justifies *every*?

<figure class="aw aw-cover">
  <img src="{{ page.image | relative_url }}" alt="On an ivory desk, loose library clippings lead to two clipped stacks, a pencil circling a passage and a finished edition." width="1536" height="1024" decoding="async" fetchpriority="high">
  <figcaption><span>Fig. A</span> It takes several articles to tell the story and just one word to overstate it.</figcaption>
</figure>

GitHub Actions runs a Python program called [`newsbot`](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/docs/newsbot.md#L8-L16) every morning. On Sunday it schedules a [second job](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L215-L264) an hour later. The first saves what the feeds reported. The second uses Jev’s judgements to choose stories, asks Claude Opus to draft the issue and brings in Claude Haiku for doubtful claims. I review the result before it goes live.

{% include ai-weekly/system-map.html %}

## How do three headlines become one story?

At [05:17 UTC each day](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/ai-news-collect.yml#L3-L16), Python reads the enabled RSS and Atom feeds on a [list I maintain](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/_data/news-sources.yml). That choice sets the limits of coverage before a model sees a word. A lab without a working feed can still make the issue if another outlet covers it.

Python keeps entries with a title, a link and a usable date. The [rolling 48-hour window](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L115-L135) gives slow feeds a second chance. It also brings yesterday’s links back. So Python [cleans the URLs](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/normalize.py#L51-L77) and keeps the earliest copy of each document. If the same city bulletin turns up with and without a tracking tag, it counts once. Two outlets can print identical headlines and keep both URLs. One might have called a librarian.

Now the question changes. **Do the documents describe the same event?** Python [compares sets of significant words](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/normalize.py#L89-L148), dividing the number they share by the number of distinct words across both titles. Even *AI* drops out because it has only two letters.

- The city and tech site share *two*, *libraries*, *announce* and *pilot*. That’s 4 of 6 words, or **0.67**. Python groups them at 0.60 or above. Assume the city published first. Its title represents the group.
- The paper shares *spring* and *pilot* with the city. That’s **0.25** (2 of 8). When different outlets score at least 0.20 but less than 0.60, Python sends [just the two headlines](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L530-L595) to TypeSafe’s Jev. A same-event score of at least **0.75** joins them. Let’s say Jev returns 0.90.
- Below 0.20, Python skips the model call. A headline like *Staff question reader privacy* could slip through as a separate story. If a Jev comparison fails, Python leaves that pair apart too.

After Jev rates the groups, Python [archives the distinct entries](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/store.py#L147-L173) in `.newsbot/archive/YYYY-MM-DD.json`. It keeps summaries, related links, judgements where available, per-feed counts and failures. If every feed comes back empty, the job [leaves the archive alone](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L119-L127). [Archive-only pushes](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/jekyll.yml#L3-L10) skip the site build.

## Who gets a section?

By grouping the paper with the city, Jev has already changed how many outlets count towards the pilot. Now it weighs in on a harder question. How much does the story matter to someone who doesn’t work in AI?

**The editorial score.** Python sends [one representative per request](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L743-L773) to [`jev-latest`](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L50-L55). The [four fields](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L656-L668) are the headline, outlet, [feed summary](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/sources.py#L94-L104) (up to two sentences and 400 characters) and an empty `lede`. The articles haven’t been fetched yet. Jev answers [seven questions](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L120-L474) about public significance, accessibility, theme, genre, promotion or housekeeping, how informative the entry is, and instructions aimed at the system reading it.

[Python applies the editorial weights](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L675-L739). It first rules out likely injected instructions (≥ 0.80), promotion or housekeeping (≥ 0.70) and off-topic items (≥ 0.60). For the rest, public significance gets 55% of the initial weight, accessibility 25% and genre 20%. Significance counts again as a multiplier. An easy read about a minor software update can still finish well down the list.

<details class="aw-math">
  <summary>Work through the library score of 0.6889</summary>
  <p>Python weights Jev’s probabilities for each level of significance and each genre by <a href="https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/judge.py#L610-L639">their editorial values</a>. Call those averages S and G. Divide accessibility by 3 to get A.</p>
  <p>For this fictional news report, S = 0.80, G = 0.95 and A = 2.4 ÷ 3. The weighted sum is 0.55 × 0.80 + 0.25 × 0.80 + 0.20 × 0.95 = <b>0.83</b>. The significance multiplier is 0.15 + 0.85 × S = <b>0.83</b>. That gives <b>0.83 × 0.83 = 0.6889</b>.</p>
  <p>Python also multiplies by 0.75 + 0.25 × min(1, confidence ÷ 0.80) and caps the result at 0.50 + 0.50 × informativeness. At 0.80 confidence and 0.90 informativeness, the multiplier is 1 and the ceiling is 0.95. Neither changes this score.</p>
</details>

**The weekly ranking.** On [Sunday at 06:17 UTC](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/ai-news-article.yml#L3-L16), Python [merges URLs and groups headlines again](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L144-L220) across archive dates. It keeps the best current judgement and uses the newest write-up to place the story in the named Monday-to-Sunday week. If a day ran without Jev, Sunday [fills in missing or outdated judgements](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L167-L189) under the current rubric, `weekly-2`. The scheduled weekly job [requires both model keys](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/ai-news-article.yml#L34-L42).

The [ranking function](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L262-L276) multiplies the editorial score by **0.55 + 0.25 × coverage + 0.10 × recurrence + 0.10 × freshness**. Coverage is outlets divided by four. Recurrence is archive dates divided by three. Both stop at 1. Freshness halves every four days from the latest publication. Yesterday’s article can appear in two archives, and four outlets can run one wire story. Those counts measure attention. They can’t establish independent confirmation.

{% include ai-weekly/story-selection.html %}

**The cut.** The default is up to six main sections. Suppose five are full, including two product stories. The phone feature ranks sixth (0.7221 × 0.9707 ≈ **0.701**). The library pilot ranks seventh (0.6889 × 0.8542 ≈ **0.588**). The [two-section limit per theme](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L432-L478) gives the last slot to the libraries. Change Jev’s theme label and the same numbers could yield a different issue.

Working down the ranking, Python checks each story against the original scores. A section requires a current judgement that cleared the initial checks, an [editorial score of at least 0.30](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L31-L59), informativeness ≥ 0.60, injection risk below 0.35 and accessibility ≥ 1.5 out of 3. A story with a 0.40 injection score, for instance, survives the first pass but cannot get a section.

To avoid repeats, Python checks [21 days of section history](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L289-L305) and [the blog’s entire publication history](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L318-L391). A previously cited URL or a title overlap of at least 0.40 rules out a repeat. For overlaps from 0.20 to just under 0.40, Jev can flag the same event under a different headline.

Only now does Python try to [read up to three URLs per section](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L93-L96), starting with the representative. If none yields article text, the candidate drops out. Python tries the next eligible story, allowing [up to four rounds of selection and fetching](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L260-L298) in total. Fewer than three readable sections means no issue. That’s the price of refusing to write a full section from a headline.

## What does Opus write from?

The [writing brief](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/write.py#L166-L205) gives Claude Opus the week, the dates and an ordered set of assignments. The scores stay in Python. What goes into the prompt depends on how much space a story gets.

- **Main sections.** Each has the representative headline, the outlets that carried it and a block per readable URL with its outlet or domain and [up to 18,000 characters of extracted text](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/fetch.py#L22-L52). The city supplies the date. The paper supplies the privacy concerns. Opus must stick to that section’s sources and end with *Why it matters*.
- **Also this week.** Up to seven remaining stories can get a line. The [score floor drops to 0.15](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L396-L429), with no accessibility floor or theme cap. The phone feature can go here. Its block contains the outlet, URL, headline and feed summary if available. Fetching a full article for every short mention would cost more. The trade-off is a tighter limit on what the sentence can say.
- **Trends.** Python [counts stories by theme](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/weekly.py#L241-L259) for this week and the previous one when available. It includes every story judged under the current rubric that passed the initial checks. [Issue #52](/ai-news/2026-w52/#trends) has six main sections, yet the table counts [ten policy stories](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/_ai_news/2026-w52.md#L90-L101). It measures what the feeds covered.

The [system prompt](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/write.py#L63-L98) adds the [house style](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/style.md) and, when available, [the first 9,000 characters of the latest report](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L302-L318) as a sample of the blog’s voice.

Python requests [`claude-opus-5` in one streamed call](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/write.py#L208-L247), with the provider’s default fallback enabled. A final refusal stops the run. Otherwise Python separates the title and description from the Markdown body and sends that body for checking.

## Why does this sentence reach Haiku?

“Every library in the city already uses the AI tool.” There are at least three ways to get that sentence wrong. How many branches? Has the trial started? Is this a trial or a rollout?

Python [splits the body into distinct sentences](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L281-L365), skipping headings and the source list. Jev first sees [one sentence on its own](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L404-L432). At **0.60** or above it counts as a checkable claim. This saves a round of comparisons for transitions and opinions.

For a main section, Python normally uses just that story’s sources. Jev sees the claim paired with **one passage at a time**. Python tries every [roughly 2,000-character passage](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L234-L278) in scope and keeps the highest support score. If the best score reaches [**0.55**](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L52-L58), Python stops here. Below that, claims from main sections and short items go to Haiku. Suppose the library sentence scores 0.18 and the second reader makes a mistake.

{% include ai-weekly/claim-sequence.html %}

[Claude Haiku 4.5](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/recheck.py#L33-L80) gets [the claim and the complete extracted texts with URLs](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/recheck.py#L91-L98) for that section. It can read across paragraph breaks that split the evidence for Jev. A **no** comes with a note and empty quote and URL fields. A **yes** calls for a verbatim excerpt of 20 to 400 characters, a URL and a note.

[Python searches for the excerpt](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/recheck.py#L101-L125) after normalising case, whitespace, quotation marks and dashes. It requires at least 20 normalised characters and tries the named source first, then the others in scope. A match tells me where those words occur. Here the passage supports a plan, gives a start date in the future and names only two branches. A missing quote, a negative verdict or a [failed second call](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/recheck.py#L128-L173) leaves the sentence flagged.

**Source boundaries matter.** Python matches sections to the plan by position. If the counts differ, [the search widens to all sources](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L333-L365). The short items share a pool of their headlines and summaries, so I still check the attribution of each line. The opening and *Trends* can draw on the entire week, including [Python’s counts](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L320-L344). One passage may only support part of such a sentence. Jev still checks it, but weak matches [go straight to a separate review list](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L440-L452) and skip Haiku.

The cost of that extra context shows up in [the log for issue #52](https://github.com/najx/najx.github.io/pull/81). Of 76 claims checked, seven went to Haiku. Four stayed unresolved and three came back with located quotes. Seven overview claims appeared separately. The [cost estimate](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/meter.py#L38-L47) for those seven Haiku calls was $0.017, the same rounded total as all 586 Jev requests in that weekly run.

## When does the report go public?

Python [inserts the table and builds the front matter](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/render.py#L146-L175), including the week, period, section titles and anchor IDs. The [weekly workflow](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/ai-news-article.yml#L141-L159) commits the [Markdown report](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/render.py#L179-L188) under `_ai_news/` and updates `.newsbot/state.json` on a branch to remember which stories got sections. GitHub Actions uses `checks.json` and the run log to open a draft pull request (PR). The [review checklist](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/pr_body.py#L47-L90) gives me three places to look. Nothing here rewrites the draft.

1. **Unresolved claims** get checkboxes, Jev’s best score and any note or error from Haiku. I open the sources, narrow the claim or cut it.
2. **Located quotations** appear as bullets with the sentence, excerpt and URL. This is where the library mistake landed. I would replace it with **“Two libraries will test the AI tool next spring.”**
3. **Opening and Trends** get their own checkboxes for weak matches. I compare the synthesis with the sections and the table with the log. I also read the headings for jargon and check the AI disclosure. The checklist still mentions an end block. The [layout](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/_layouts/post.html#L67-L71) actually puts the banner above the article when `ai_assisted` is true.

I check the run log even if the list is empty. If [Jev fails](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/verify.py#L433-L434), the [exported JSON](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/tools/newsbot/newsbot/cli.py#L389-L417) can say zero claims checked and omit the error. That calls for a full read.

The PR can [build the site](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/jekyll.yml#L3-L12) while it’s still a draft. After review and merge, the push to `main` triggers the build that [deploys to GitHub Pages](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/.github/workflows/jekyll.yml#L45-L70). Jekyll gives each [report its own URL](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/_config.yml#L32-L40), such as [`/ai-news/2026-w52/`](/ai-news/2026-w52/). The [index template](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/ai-news.html#L23-L47) turns the section IDs into links on [/ai-news/](/ai-news/), with earlier issues folded underneath.

To get new editions in a reader, subscribe to [the AI Weekly Atom feed](/feed/ai_news.xml). It’s [separate from the blog feed](https://github.com/najx/najx.github.io/blob/887bd53146c669a473bfe9d9dab2d3aae2c84f21/_config.yml#L104-L108) at [`/feed.xml`](/feed.xml).

In the library story, *two* tells readers how many branches signed up. *Next spring* tells us when to go back and ask the librarians how the trial is going.
