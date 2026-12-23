---
layout: default
permalink: /reading/papers/
title: "Papers I’m reading"
nav: false
pagination:
  enabled: false
---

<link rel="stylesheet" href="{{ '/assets/css/xun-style.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/reading.css' | relative_url }}">

<div class="post rl-index rl-catalog">
<a class="rl-return" href="{{ '/reading/' | relative_url }}">← Reading</a>
<h1 class="post-title">{{ page.title | escape }}</h1>
{% assign entries = site.posts | where: "shelf", "paper" %}
{% for entry in entries %}
<article>
<a class="rl-entry" href="{{ entry.url | relative_url }}">
{% if entry.thumbnail and entry.thumbnail != "" %}
<img class="rl-cover" src="{{ entry.thumbnail | relative_url | escape }}" alt="" loading="lazy">
{% endif %}
<div class="rl-copy">
<h2>{{ entry.title | escape }}</h2>
{% if entry.byline and entry.byline != "" %}<span class="rl-by">{{ entry.byline | escape }}</span>{% endif %}
{% if entry.description and entry.description != "" %}<p>{{ entry.description | escape }}</p>{% endif %}
<span class="rl-more">{{ entry.action | default: "Read notes" | escape }} <span aria-hidden="true">→</span></span>
</div>
</a>
</article>
{% else %}
<p class="rl-empty">Nothing here yet.</p>
{% endfor %}
<nav class="rl-pages" aria-label="Archive pages" hidden><a>← Newer posts</a><a>Older posts →</a></nav>
</div>

<script>
(() => {
  const root = document.querySelector(".rl-catalog");
  const items = root.querySelectorAll("article");
  const size = 10;
  if (items.length <= size) return;
  const nav = root.querySelector(".rl-pages");
  const [prev, next] = nav.querySelectorAll("a");
  const last = Math.ceil(items.length / size);
  const current = Math.max(1, Math.min(last, parseInt(new URLSearchParams(location.search).get("page"),10) || 1));
  items.forEach((item, i) => { item.hidden = Math.floor(i / size) + 1 !== current; });
  prev.hidden = current === 1;
  next.hidden = current === last;
  if (!prev.hidden) prev.href = "?page=" + (current - 1);
  if (!next.hidden) next.href = "?page=" + (current + 1);
  nav.hidden = false;
})();
</script>
