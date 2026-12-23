---
layout: default
published: false # Change to true when ready to publish
title: "Book title"
shelf: book
byline: "Author · Year"
description: "A question or moment from the book that stayed with me."
thumbnail: "" # Optional. Example: "/assets/img/cover.jpg"
action: "Read notes"
---

<link rel="stylesheet" href="{{ '/assets/css/xun-style.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/reading.css' | relative_url }}">
<article class="reading-essay" markdown="1">
<a class="rl-back" href="{{ '/reading/' | relative_url }}">← Reading</a>
<h1>{{ page.title | escape }}</h1>
<div class="rl-meta">{{ page.byline | escape }}</div>

What made me pick this book up?

## A passage I keep thinking about

Describe the passage in your own words and add a page number if useful.

## What I’m taking away

Write about an idea you might bring into a class, a conversation, or your research.

<!-- Optional image inside the post: replace the filename and uncomment the line below. -->
<!-- ![Describe the image](/assets/img/figure.png) -->

</article>
