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

[AI Weekly](/ai-news/) is my weekly roundup of AI news for readers who want to know what happened and why it matters. Here’s how an edition comes together.

<img src="{{ page.image | relative_url }}" alt="Newspaper clippings, marked-up notes and a finished edition on an editor’s desk." width="1536" height="1024" style="width:100%;height:auto">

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

Jev, an AI model, looks at each story’s headline, source and any summary in the feed. It helps answer two questions. Who could this affect outside the AI industry? How much background knowledge would a reader need to follow it?

The feed uses Jev’s assessments to filter out likely promotions, routine notices and off-topic items. It also screens for instructions hidden in the text that try to influence the selection.

On Sunday, the system weighs those assessments alongside how widely and how recently each story was covered. It picks a handful of stories across different topics for the main sections.

<img src="{{ '/assets/img/how-ai-weekly-works/from-feeds-to-edition.webp' | relative_url }}" alt="A stack of clippings narrows to a few stories for one weekly edition." width="1440" height="960" style="width:100%;height:auto" loading="lazy">

Claude drafts the edition from the source articles it can read. The main stories explain what happened and why it matters. A shorter roundup gives readers a few more stories to follow.

## Check and publish

The system checks the draft’s factual claims against the source material and flags passages that need a closer look.

<img src="{{ '/assets/img/how-ai-weekly-works/claim-and-source.webp' | relative_url }}" alt="A magnifying glass highlights the source passage behind a claim in the draft." width="1440" height="960" style="width:100%;height:auto" loading="lazy">

The draft arrives in a GitHub pull request. I read it, go back to the sources where needed, and edit it before merging.

<div class="weekly-flow">
  <strong>Automated checks</strong>
  <span aria-hidden="true">→</span>
  <strong>My review</strong>
  <span aria-hidden="true">→</span>
  <strong>Website and Atom feed</strong>
</div>

Once I merge it, the edition appears on [the AI Weekly page](/ai-news/) and in [the Atom feed](/feed/ai_news.xml). Each edition links to its sources so you can follow the stories yourself.
