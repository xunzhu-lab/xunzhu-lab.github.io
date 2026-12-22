---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 6
---
{% assign bio = site.data.cv.cv %}
<style>
#xz-cv{--ink:var(--global-theme-color,#155a82);--rule:var(--global-divider-color,#b6bec8);line-height:1.55;overflow-wrap:anywhere;scroll-margin-top:5rem}
#xz-cv a{color:var(--ink);text-underline-offset:.2em}
#xz-cv .xz-top{display:flex;flex-wrap:wrap;gap:1rem;justify-content:space-between;align-items:center;margin-bottom:1rem}
#xz-cv small{font-size:.8rem;letter-spacing:.09em;text-transform:uppercase}
#xz-cv h1{font-size:2.4rem;font-weight:400;margin:.2rem 0}
#xz-cv .xz-pdf{padding:.5rem .9rem;border:1px solid;border-radius:.3rem;text-decoration:none;font-weight:600}
#xz-cv .xz-pdf:hover{text-decoration:underline}
#xz-cv .xz-body{display:grid;grid-template-columns:23% minmax(0,1fr);gap:5%;margin-top:2rem;align-items:start}
#xz-cv nav{position:sticky;top:5rem;max-height:calc(100vh - 6rem);overflow:auto;border-top:1px solid var(--rule);padding-top:.8rem}
#xz-cv nav a{display:block;padding:.29rem 0;line-height:1.3;font-size:.91rem;text-decoration:none}
#xz-cv nav a:hover{text-decoration:underline}
#xz-cv section{border-top:1px solid var(--rule);scroll-margin-top:5rem;padding:1rem 0 2rem}
#xz-cv h2{font-size:1.58rem;line-height:1.2;font-weight:500;margin:0 0 1rem;text-wrap:balance}
#xz-cv h3{font-size:1.2rem;color:var(--ink);margin:1.5rem 0 .7rem}
#xz-cv h4{font-size:1.02rem;font-weight:600;margin:1.1rem 0 .4rem}
#xz-cv p{margin:0 0 .4rem}
#xz-cv .xz-ref{margin-bottom:1.1rem;padding-left:1.3rem;text-indent:-1.3rem}
#xz-cv .xz-ref a{font-size:.88em}
#xz-cv .xz-row{display:grid;grid-template-columns:7rem minmax(0,1fr);gap:.5rem;margin-bottom:1.25rem}
#xz-cv .xz-row span,#xz-cv .xz-fee{color:var(--ink);font-weight:600}
#xz-cv .xz-fee{display:block}
#xz-cv .xz-back{display:block;text-align:right;font-size:.85rem;margin-top:1rem}
@media(max-width:780px),print{
#xz-cv .xz-body{display:block}
#xz-cv nav{position:static;max-height:none;columns:2;margin-bottom:1rem}
#xz-cv nav a{break-inside:avoid}
#xz-cv .xz-row{display:block}
}
@media print{#xz-cv nav,#xz-cv .xz-back,#xz-cv .xz-pdf{display:none}#xz-cv p,#xz-cv .xz-row{break-inside:avoid}}
</style>
<article id="xz-cv">
<div class="xz-top">
<div><small>Curriculum vitae · {{ bio.updated }}</small><h1>{{ bio.name }}</h1></div>
<a class="xz-pdf" href="{{ '/assets/pdf/Xun-Zhu-CV.pdf' | relative_url }}" download>Download CV (PDF) ↓</a>
</div>
<p>{{ bio.label }}, Department of Communication · University of Kentucky<br>{{ bio.location }}</p>
<a href="mailto:{{ bio.email }}">{{ bio.email }}</a> · <a href="{{ bio.orcid }}">ORCID ↗</a>
<div class="xz-body">
<nav aria-label="CV sections">
{% for part in bio.sections %}
<a href="#{{ part.id }}">{{ part.title | escape }}</a>
{% endfor %}
</nav>
<div>
{% for part in bio.sections %}
<section id="{{ part.id }}">
<h2>{{ part.title | escape }}</h2>
{% for entry in part.entries %}
{{ entry }}
{% endfor %}
<a class="xz-back" href="#xz-cv">Back to top ↑</a>
</section>
{% endfor %}
</div>
</div>
</article>
