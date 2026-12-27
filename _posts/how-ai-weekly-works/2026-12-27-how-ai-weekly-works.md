---
title: "How AI Weekly Turns a Week of Headlines Into One Report"
date: 2026-12-27 00:00:00 +01:00
tags: [AI 🤖]
description: >-
  Inside the pipeline behind /ai-news/: how it collects headlines, picks
  stories, checks the draft against its sources, and leaves the final call
  to a human editor.
image: /assets/img/how-ai-weekly-works/from-feeds-to-edition.webp
lang: en
published: true
comments: false
ai_assisted: true
---

Suppose a city announces that two of its libraries will try an AI tool next spring. The city posts the announcement. A technology site covers the pilot. A local paper leads with what the librarians think. By Sunday there are three links, three headlines, and one story to explain. If the draft says the tool is already in use across the city, those three links will look reassuring. The sentence will still be wrong.

That made-up example captures two jobs behind [AI Weekly](/ai-news/): deciding when several articles describe the same event, and checking what those articles actually say. The code behind the digest is a Python tool called `newsbot`. It works in two rhythms. Every morning it collects and scores headlines. On Sunday it turns the week's archive into a draft for review.

<figure class="ai-weekly-art">
  <img src="/assets/img/how-ai-weekly-works/from-feeds-to-edition.webp" alt="Newspaper clippings on the left are gathered into one folded edition on the right." width="1440" height="960" decoding="async">
</figure>

<style>
.ai-weekly-art, .ai-weekly-flow { margin: 2em 0; }
.ai-weekly-art img { display: block; width: 100%; height: auto; border-radius: 6px; }
.ai-weekly-art figcaption, .ai-weekly-flow figcaption { margin-top: .75em; text-align: left; font-size: .9em; }
.ai-weekly-flow ol { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: .55rem; padding: 0; margin: 0; list-style: none; }
.ai-weekly-flow li { border: 1px solid currentColor; border-radius: 6px; padding: .7rem; margin: 0; line-height: 1.4; }
.ai-weekly-flow strong, .ai-weekly-flow span { display: block; }
.ai-weekly-flow span { font-size: .83em; margin-top: .3em; }
@media (max-width: 600px) {
  .ai-weekly-flow ol { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
</style>

<figure class="ai-weekly-flow">
  <ol role="list" aria-label="The four stages of AI Weekly, in order">
    <li><strong>Collect</strong><span>Daily · RSS and Atom into JSON</span></li>
    <li><strong>Choose</strong><span>Sunday · Group, rank, fetch</span></li>
    <li><strong>Draft &amp; check</strong><span>Sunday · Write from sources</span></li>
    <li><strong>Review &amp; publish</strong><span>After review · Merge and build</span></li>
  </ol>
  <figcaption>GitHub Actions runs the first three stages. The fourth starts with a draft pull request.</figcaption>
</figure>

## Every morning, save the headlines

At 05:17 UTC, a GitHub Actions job is scheduled to read RSS and Atom feeds from news outlets, research labs, and independent writers. It keeps entries in a rolling 48-hour window. That overlap gives a headline another chance to show up if a feed is slow to update or a run is missed. A failed feed goes into the day's archive alongside data from the feeds that answered.

The first pass removes duplicates by cleaned URL. An article shared with and without a tracking tag counts as one document. Two outlets can run the exact same wire headline and both links stay. The next pass groups documents into stories by comparing the significant words in their titles. When the overlap is ambiguous, the pipeline can ask Jev, TypeSafe's model, whether the titles describe the same event. A pair with very little vocabulary in common may slip through. That matters when one headline says *library pilot* and another leads with *librarians raise concerns*.

Jev also scores how much a story matters beyond the AI industry, how much background a reader needs, and whether the feed entry gives enough detail to assess it. It labels the theme and genre, and flags things like promotion or instructions embedded in the feed text. The daily job saves the entries, scores, and feed failures under `.newsbot/archive/`. These archive commits skip the site's rebuild, so collecting a headline does nothing to the page a reader sees. [Source list](https://github.com/najx/najx.github.io/blob/main/_data/news-sources.yml) · [Daily workflow](https://github.com/najx/najx.github.io/blob/main/.github/workflows/ai-news-collect.yml)

## On Sunday, decide what deserves a section

The Sunday job is scheduled for 06:17 UTC. It joins the daily archives, groups coverage across days, and keeps stories for the Monday-to-Sunday period named in the issue. The code starts with Jev's editorial score and adjusts the ranking using three things it can count itself: how many outlets covered the story, how many daily archives it appeared in, and how recent the reporting is. Multiple outlets can move a story up the list. They may still be repeating the same wire report, so that count says little about how many people independently confirmed it.

The default is up to six main stories, with at most two on the same theme. The pipeline checks previous issues and blog posts for repeat coverage. It then tries to fetch up to three write-ups for each selected story. If none can be read, the story loses its slot and the job tries the next candidate. Short entries under *Also this week* can rely on a feed headline and summary. If fewer than three main stories make it through, there is no issue that week. [Selection code](https://github.com/najx/najx.github.io/blob/main/tools/newsbot/newsbot/weekly.py)

## Follow each claim back to the source

Claude Opus writes from the fetched articles, the house style guide, and a previous issue for tone. Main sections end with *Why it matters*. The *Trends* table comes from counts the code computes from the curated feeds, so it describes what this pipeline saw that week. In [AI Weekly #52](/ai-news/2026-w52/), for example, the table lists 10 policy and regulation stories, while six stories across all themes get their own sections.

<figure class="ai-weekly-art">
  <img src="/assets/img/how-ai-weekly-works/claim-and-source.webp" alt="A red line connects an underlined sentence in a draft to a marked passage in a source document." width="1440" height="960" loading="lazy" decoding="async">
  <figcaption>The checker looks for a passage that supports the sentence as written.</figcaption>
</figure>

Back at the library, *two branches will try it next spring* supports a planned pilot at two branches. It leaves three problems in *the city already uses it in every branch*: the timing, the scope, and the difference between a trial and a rollout.

After the draft, Jev picks out checkable claims and looks for support in passages from the sources used for that section. Claude Haiku takes a second look at the claims Jev flags. It has to quote the passage it relies on, and the code checks that the quote occurs in the source. That still leaves the question of interpretation. A real quotation can be read too broadly, and an opening paragraph can draw together several articles in a way that no single passage supports. The pull request calls out unresolved claims and lists the overview and *Trends* findings separately for the reviewer. [Verification code](https://github.com/najx/najx.github.io/blob/main/tools/newsbot/newsbot/verify.py) · [Second reading](https://github.com/najx/najx.github.io/blob/main/tools/newsbot/newsbot/recheck.py)

## A merge is what makes it public

The weekly job opens a draft pull request with the Markdown report and its review checklist. That's where a person can open the sources, fix an overstatement, or cut a sentence altogether. Once the report is reviewed and merged, Jekyll builds the site. It uses the report's metadata to show the latest issue and its section links on `/ai-news/`, with earlier issues underneath. The reports have their own subscription feed. [Weekly workflow](https://github.com/najx/najx.github.io/blob/main/.github/workflows/ai-news-article.yml) · [Feed index template](https://github.com/najx/najx.github.io/blob/main/ai-news.html)

The next time a headline in the digest catches your eye, open its section, read *Why it matters*, then follow the links at the bottom of the issue. That last click is the shortest way back from the weekly summary to the reporting it came from.

[Browse AI Weekly](/ai-news/) · [Subscribe in a feed reader](/feed/ai_news.xml) · [Read the newsbot documentation](https://github.com/najx/najx.github.io/blob/main/docs/newsbot.md)
