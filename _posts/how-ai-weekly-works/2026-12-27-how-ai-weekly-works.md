---
title: "How does the ai-news feed work?"
date: 2026-12-27 00:00:00 +01:00
permalink: /how-ai-weekly-works/
tags: [AI 🤖]
description: >-
  How AI Weekly collects AI news, picks the stories that matter, and turns them into a weekly edition I review before publishing.
excerpt: "From daily headlines to a weekly edition, with a human review before it goes live."
image: /assets/img/how-ai-weekly-works/editorial-desk.webp
lang: en
published: true
comments: false
ai_assisted: false
---

<link rel="stylesheet" href="{{ '/assets/css/how-ai-weekly-works.css' | relative_url }}">

[AI Weekly](/ai-news/) is my weekly roundup of AI news for readers who want to know what happened and why it matters. I use AI throughout the editorial process. [TypeSafe’s Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) helps select the stories, Claude writes the draft, and both help check it against the sources. I review each edition before publishing.

<img src="{{ page.image | relative_url }}" alt="An open laptop, a pencil and newspaper clippings on an editor’s desk." width="1536" height="1024" style="width:100%;height:auto">

## Collect the news

Every morning, a job reads the RSS and Atom feeds on a list I maintain. It removes duplicate links and groups headlines that appear to cover the same event. It saves the results so the Sunday run has a week of coverage to work from.

<div class="weekly-flow">
  <strong>Daily feeds</strong>
  <span aria-hidden="true">→</span>
  <strong>Related headlines</strong>
  <span aria-hidden="true">→</span>
  <strong>Weekly shortlist</strong>
</div>

## Pick the stories and write the draft

Jev looks at headlines and feed summaries to help filter out promotions and off-topic items. It also assesses how much a story matters beyond the AI industry and how easy it is to follow.

On Sunday, the system combines those assessments with how widely and recently each story was covered to pick a handful of stories across different topics.

<img src="{{ '/assets/img/how-ai-weekly-works/from-feeds-to-edition.webp' | relative_url }}" alt="A hand selects a story about a microchip from a pile of news clippings." width="1536" height="1024" style="width:100%;height:auto" loading="lazy">

Claude drafts the edition from the source articles it can read. The main stories explain what happened and why it matters. A shorter roundup gives readers a few more stories to follow.

## Check and publish

Jev checks factual claims against the sources. Claude Haiku takes a second look at some of the claims Jev flags.

<img src="{{ '/assets/img/how-ai-weekly-works/claim-and-source.webp' | relative_url }}" alt="A magnifying glass enlarges an underlined passage beside a matching line in another article." width="1536" height="1024" style="width:100%;height:auto" loading="lazy">

The draft arrives in a GitHub pull request. I read it, go back to the sources where needed, and edit it before merging.

<div class="weekly-flow">
  <strong>Automated checks</strong>
  <span aria-hidden="true">→</span>
  <strong>My review</strong>
  <span aria-hidden="true">→</span>
  <strong>Website and Atom feed</strong>
</div>

Once I merge it, the edition appears on [the AI Weekly page](/ai-news/) and in [the Atom feed](/feed/ai_news.xml). Each edition links to its sources so you can follow the stories yourself.
