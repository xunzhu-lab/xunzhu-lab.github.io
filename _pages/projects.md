---
layout: default
title: projects
permalink: /projects/
nav: true
nav_order: 2
---

<style>
.xr{--pink:var(--global-theme-color,#ad117e);--rule:var(--global-divider-color,#d8d6dd);--tone:var(--pink);color:var(--global-text-color,inherit);line-height:1.57;overflow-wrap:anywhere}
.xr h1{font-size:2.35rem;line-height:1.15;font-weight:400;margin:0 0 1rem}
#research-map{--rose:#9b205f;--sea:#006960;--iris:#5043a3;--ink:var(--global-text-color,#20252b);color:var(--ink);line-height:1.55}
html[data-theme="dark"] #research-map{--rose:#ff99cb;--sea:#72e2cf;--iris:#bcb6ff;--ink:var(--global-text-color,#eee)}
#research-map [hidden]{display:none!important}
#research-map .intro{font-size:1.12rem;line-height:1.65;max-width:78ch;margin:0;text-wrap:pretty}
#research-map .intro strong{font-weight:600}
#research-map .explorer{display:grid;grid-template-columns:minmax(0,43fr) minmax(0,57fr);gap:clamp(1.6rem,4vw,3.4rem);align-items:center;margin:2.1rem 0}
#research-map .diagram svg{width:100%;display:block;margin:auto;overflow:visible}
#research-map .hint{text-align:center;font-size:.9rem;margin:1rem 0 0;line-height:1.4}
#research-map [data-area="stigma"],#research-map [data-group="stigma"]{--tone:var(--rose)}
#research-map [data-area="language"],#research-map [data-group="language"]{--tone:var(--sea)}
#research-map [data-area="networks"],#research-map [data-group="networks"]{--tone:var(--iris)}
#research-map [data-area]{cursor:pointer;color:var(--tone);outline:none;-webkit-tap-highlight-color:transparent}
#research-map .disc{stroke:currentColor;stroke-width:1.6;stroke-opacity:.68;fill:currentColor;fill-opacity:.09;transition:fill-opacity .18s,stroke-width .18s}
#research-map [aria-pressed="true"] .disc{stroke-width:3.4;stroke-opacity:1;fill-opacity:.21}
#research-map [data-area]:focus-visible .disc{stroke:var(--ink);stroke-dasharray:5 4;stroke-width:3}
#research-map svg text{fill:currentColor;font-family:inherit;font-size:22px;font-weight:600;text-anchor:middle;user-select:none;pointer-events:none}

#research-map .stack{display:grid;gap:1rem}
#research-map .tile{display:block;color:inherit;border:1px solid var(--rule);border-radius:13px;padding:1.1rem 1.35rem;text-decoration:none;background:linear-gradient(120deg,color-mix(in srgb,var(--tone) 5%,transparent),transparent);transition:border-color .18s}
#research-map .tile:is(:hover,:focus-visible){border-color:var(--tone);text-decoration:none;transform:none}
#research-map .tile:focus-visible{outline:2px solid var(--tone);outline-offset:3px}
#research-map .cap{display:flex;align-items:center;justify-content:space-between;color:var(--tone)}
#research-map .cap svg{width:37px;height:27px}
#research-map .cap span{font:normal 1.45rem/1 Arial,sans-serif}
#research-map .tile h2{font-size:1.17rem;font-weight:600;line-height:1.3;margin:.68rem 0 .35rem;text-wrap:pretty}
#research-map .tile p{font-size:1rem;line-height:1.5;margin:0;text-wrap:pretty}
#research-map .browse{display:block;border-top:1px solid var(--rule);padding-top:1rem;color:var(--pink);font-size:.97rem}
@media(prefers-reduced-motion:no-preference){#research-map .tile{animation:xr-show .2s ease-out}
@keyframes xr-show{from{opacity:0;transform:translateX(-8px)}to{opacity:1;transform:none}}}
@media(max-width:740px){#research-map .explorer{grid-template-columns:minmax(0,1fr);margin:1.4rem 0;gap:1.6rem}#research-map .diagram svg{max-width:310px}#research-map .hint{font-size:.86rem;margin-top:.6rem}#research-map .intro{font-size:1.02rem}#research-map .tile{padding:1rem}}
@media print{#research-map .diagram{display:none}#research-map .explorer{display:block}#research-map .tile[hidden]{display:block!important}}
</style>

<div class="xr" id="research-map"><h1>projects</h1><p class="intro">My research lies at the intersection of <strong>prejudice</strong>, <strong>language</strong>, and <strong>networks</strong>. I study how language shapes our beliefs about other groups, how those beliefs spread through communication networks, and how they connect to one another in cognitive networks. I also examine how communication can change these shared beliefs.</p>
<div class="explorer">
<div class="diagram" hidden>
<svg viewBox="0 0 440 400" role="group" aria-label="Research areas" aria-describedby="area-hint">
<g role="button" data-area="stigma" aria-label="Prejudice" tabindex="0" aria-pressed="false" aria-controls="project-list">
<circle class="disc" cx="220" cy="133" r="126"/>
<text x="220" y="106">Prejudice</text>
</g>
<g role="button" data-area="language" aria-label="Language" tabindex="0" aria-pressed="false" aria-controls="project-list">
<circle class="disc" cx="135" cy="265" r="126"/>
<text x="115" y="292">Language</text>
</g>
<g role="button" data-area="networks" aria-label="Networks" tabindex="0" aria-pressed="false" aria-controls="project-list">
<circle class="disc" cx="305" cy="265" r="126"/>
<text x="325" y="292">Networks</text>
</g>
</svg>
<p class="hint" id="area-hint">Hover or tap a circle to explore projects.</p>
</div>
<div>
<div id="project-list" class="stack" aria-live="polite" aria-atomic="true">
<a class="tile" data-group="stigma" id="storytelling" href="{{ '/projects/storytelling/' | relative_url }}">
<div class="cap"><svg width="46" height="33" viewBox="0 0 46 33" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.55" stroke-linecap="round" stroke-linejoin="round"><path d="M3 4Q14 2 23 8Q33 2 43 4V26Q33 24 23 30Q14 24 3 26Z M23 8V30 M8 10l10 2M8 15l10 2M28 12l10-2M28 17l10-2"/></svg><span aria-hidden="true">→</span></div>
<h2>Storytelling and prejudice reduction</h2>
<p>What changes for the person who writes the story?</p>
</a>
<a class="tile" data-group="stigma" id="stigma" href="{{ '/projects/stigma/' | relative_url }}">
<div class="cap"><svg width="46" height="33" viewBox="0 0 46 33" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.55" stroke-linecap="round" stroke-linejoin="round"><path d="M23 3v26M14 29h18M6 9l34-3M10 9l-7 12q7 8 14 0L10 9M36 7l-7 12q7 8 14 0L36 7M3 21h14M29 19h14"/></svg><span aria-hidden="true">→</span></div>
<h2>Stigma, health behavior, and equity</h2>
<p>How does stigma shape health behavior, and who benefits when we challenge it?</p>
</a>
<a class="tile" data-group="language" id="language" href="{{ '/projects/language/' | relative_url }}">
<div class="cap"><svg width="46" height="33" viewBox="0 0 46 33" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.55" stroke-linecap="round" stroke-linejoin="round"><path d="M2 16h4m3-5v10m5-16v22m5-18v14m5-10v6m6-11q8 8 0 16m6-21q13 13 0 26"/></svg><span aria-hidden="true">→</span></div>
<h2>Language, coping, and social influence</h2>
<p>What do our words reveal about how we cope, and how do they shape others’ responses?</p>
</a>
<a class="tile" data-group="networks" id="connectors" href="{{ '/projects/connectors/' | relative_url }}">
<div class="cap"><svg width="46" height="33" viewBox="0 0 46 33" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.55" stroke-linecap="round" stroke-linejoin="round"><path d="M6 6l5 19 12-9L6 6M40 6l-5 19-12-9L40 6"/><circle cx="6" cy="6" r="2.6" fill="currentColor"/><circle cx="11" cy="25" r="2.6" fill="currentColor"/><circle cx="23" cy="16" r="2.6" fill="currentColor"/><circle cx="40" cy="6" r="2.6" fill="currentColor"/><circle cx="35" cy="25" r="2.6" fill="currentColor"/></svg><span aria-hidden="true">→</span></div>
<h2>Opinion leaders and belief networks</h2>
<p>How do people connect groups, and how do beliefs connect attitudes?</p>
</a>
</div></div></div>
<a class="browse" href="{{ '/publications/' | relative_url }}">Browse all publications →</a></div>

<script>
(function () {
  const root = document.getElementById('research-map');
  const areas = Array.from(root.querySelectorAll('[data-area]'));
  const cards = Array.from(root.querySelectorAll('[data-group]'));
  const diagram = root.querySelector('.diagram');
  let timer, active;
  function select(area) {
    clearTimeout(timer);
    if (active === area) return;
    active = area;
    areas.forEach(g => g.setAttribute('aria-pressed', String(g.dataset.area === area)));
    cards.forEach(card => { card.hidden = card.dataset.group !== area; });
  }
  areas.forEach(g => {
    const area = g.dataset.area;
    g.addEventListener('pointermove', e => {
      clearTimeout(timer);
      if (e.pointerType === 'mouse') timer = setTimeout(() => select(area), 160);
    });
    g.addEventListener('pointerleave', () => clearTimeout(timer));
    g.addEventListener('click', () => select(area));
    g.addEventListener('keydown', e => {
      if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); select(area); }
    });
  });
  diagram.hidden = false;
  select('stigma');
})();
</script>

