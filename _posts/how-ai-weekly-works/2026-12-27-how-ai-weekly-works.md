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

[AI Weekly](/ai-news/) is my weekly roundup of AI news for readers who want to know what happened and why it matters. Here’s how an edition comes together.

## Collect the news

Every morning, a job reads the RSS and Atom feeds on a list I maintain. It removes duplicate links and groups headlines that appear to cover the same event. It saves the results so the Sunday run has a week of coverage to work from.

## Pick the stories and write the draft

On Sunday, the system looks across those stories and picks a handful to cover in more depth. It looks for stories with consequences beyond the AI industry, considers how widely they were covered, and makes room for different topics.

Claude drafts the edition from the source articles it can read. The main stories explain what happened and why it matters. A shorter roundup gives readers a few more stories to follow.

## Check and publish

The system checks the draft’s factual claims against the source material and flags passages that need a closer look. The draft arrives in a GitHub pull request. I read it, go back to the sources where needed, and edit it before merging.

Once I merge it, the edition appears on [the AI Weekly page](/ai-news/) and in [the Atom feed](/feed/ai_news.xml). Each edition links to its sources so you can follow the stories yourself.
