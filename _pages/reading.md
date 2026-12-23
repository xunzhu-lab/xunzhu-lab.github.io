---
layout: default
permalink: /reading/
title: reading
nav: true
nav_order: 6
pagination:
  enabled: false
---

<link rel="stylesheet" href="{{ '/assets/css/xun-style.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/reading.css' | relative_url }}">

<div id="reading-log" class="post rl-index">
<h1 class="post-title">reading</h1>
{% assign groups = "book,paper,other" | split: "," %}
{% assign headings = "Books I’m reading|Papers I’m reading|Odds & ends" | split: "|" %}
{% assign paths = "/reading/books/|/reading/papers/|/reading/other/" | split: "|" %}
{% assign has_posts = false %}
{% for group in groups %}
{% assign entries = site.posts | where: "shelf", group %}
{% if entries.size > 0 %}
{% assign has_posts = true %}
<section aria-labelledby="shelf-{{ group }}">
<h2 id="shelf-{{ group }}">{{ headings[forloop.index0] | escape }}</h2>
{% for entry in entries limit:1 %}
<article>
<a class="rl-entry" href="{{ entry.url | relative_url }}">
{% if entry.thumbnail and entry.thumbnail != "" %}
<img class="rl-cover" src="{{ entry.thumbnail | relative_url | escape }}" alt="" loading="lazy">
{% endif %}
<div class="rl-copy">
<h3>{{ entry.title | escape }}</h3>
{% if entry.byline and entry.byline != "" %}<span class="rl-by">{{ entry.byline | escape }}</span>{% endif %}
{% if entry.description and entry.description != "" %}<p>{{ entry.description | escape }}</p>{% endif %}
<span class="rl-more">{{ entry.action | default: "Read notes" | escape }} <span aria-hidden="true">→</span></span>
</div>
</a>
</article>
{% endfor %}
{% if entries.size > 1 %}
<a class="rl-all" href="{{ paths[forloop.index0] | relative_url }}" aria-label="Show all — {{ headings[forloop.index0] | escape }}">Show all <span aria-hidden="true">→</span></a>
{% endif %}
</section>
{% endif %}
{% endfor %}
{% unless has_posts %}
<p class="rl-empty">I’ll share notes here as I read.</p>
{% endunless %}
</div>
