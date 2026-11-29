---
# New post:  hugo new content blog/<slug>
# Add a LANDSCAPE image named featured.jpg next to this file, about 1600x840 (it becomes the hero,
# the card thumbnail and the social-sharing image). Portrait book covers make a very tall hero.
# Don't repeat a category as a tag: both show up as badges.
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
# <title> tag for Google (50-60 chars). Lead with the phrase a parent would search for.
seoTitle: ""
# Meta description (140-160 chars): what the reader will learn, ending with a reason to click.
description: ""
# One-sentence teaser shown on the blog cards and the home page.
summary: ""
date: {{ .Date }}
draft: true
authors: ["amani-aseel"]      # amani-aseel | maurizio-dusi
# Reuse existing categories so posts appear on the category landing pages:
# Children, Self-Help, Cultural Heritage, Workbooks
categories: ["Children"]
tags: []
# Books to promote at the end of the post (folder names in content/books/).
# Renders a cover + "Get it on Amazon" call-to-action card automatically.
books: []
# Describe the featured image for screen readers and image search.
imageAlt: ""
---

{{</* lead */>}}
Open with the problem your reader is living through, in one or two sentences.
{{</* /lead */>}}

> [!TIP] **In short**
> Two or three sentences that answer the question of the post, so skimmers get the value straight away.

## Start with a question your reader would ask

Short paragraphs, plain words, concrete examples from home or the classroom.
Use question-style H2s (they feed the table of contents and match how people search).

## Try it today

Give one small action they can do in five minutes. This is the part people share and come back for.

## Questions parents ask

**A common question?**
A direct two-sentence answer.

## Keep the conversation going

Link to related posts and books: [Children's Books](/categories/children/).
Finish by inviting a reply or a share.
