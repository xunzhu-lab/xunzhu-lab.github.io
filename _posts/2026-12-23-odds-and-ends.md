---
layout: default
published: false # Change to true when ready to publish
title: "Post title"
shelf: other
byline: "A field note or tutorial"
description: "A short preview of what readers will find here."
thumbnail: "" # Optional. Example: "/assets/img/cover.jpg"
action: "Read more"
---

<link rel="stylesheet" href="{{ '/assets/css/xun-style.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/reading.css' | relative_url }}">
<article class="reading-essay" markdown="1">
<a class="rl-back" href="{{ '/reading/' | relative_url }}">← Reading</a>
<h1>{{ page.title | escape }}</h1>
<div class="rl-meta">{{ page.byline | escape }}</div>

Start with the question, observation, or problem that prompted this post.

## A closer look

Add your example here. For a tutorial, use a code block like this one.

```r
scores <- c(2, 4, 6)
mean(scores)
# 4
```

## What to try next

Describe a variation, a useful resource, or a question to explore.

<!-- Optional image inside the post: replace the filename and uncomment the line below. -->
<!-- ![Describe the image](/assets/img/figure.png) -->

</article>
