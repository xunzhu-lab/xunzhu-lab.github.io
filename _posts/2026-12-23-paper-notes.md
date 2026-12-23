---
layout: default
published: false # Change to true when ready to publish
title: "Paper title"
shelf: paper
byline: "Authors · Journal · Year"
description: "What caught my attention about this study."
thumbnail: "" # Optional. Example: "/assets/img/cover.jpg"
action: "Read notes"
---

<link rel="stylesheet" href="{{ '/assets/css/xun-style.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/reading.css' | relative_url }}">
<article class="reading-essay" markdown="1">
<a class="rl-back" href="{{ '/reading/' | relative_url }}">← Reading</a>
<h1>{{ page.title | escape }}</h1>
<div class="rl-meta">{{ page.byline | escape }}</div>

<!-- Replace the example link with the DOI and remove the comment markers. -->
<!-- [Read the paper](https://doi.org/your-doi) -->

What question led me to this paper?

## What the authors did

Describe the study and the finding you want to remember.

## What I’m still wondering

Write about a limitation, a possible follow-up, or a connection to another paper.

<!-- Optional image inside the post: replace the filename and uncomment the line below. -->
<!-- ![Describe the image](/assets/img/figure.png) -->

</article>
