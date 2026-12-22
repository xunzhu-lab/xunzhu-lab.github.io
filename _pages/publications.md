---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 3
---

{% assign zp_files = site.static_files | where_exp: 'file', 'file.path contains "/assets/pdf/"' | map: 'path' %}
<style>
#zhu-pubs .zp-actions button:disabled{cursor:default;color:inherit;opacity:.58;font-size:.84rem;padding:.3rem .75rem;min-width:3.7rem;border-radius:.3rem}
#zhu-pubs{--accent:var(--global-theme-color,#136487);--line:var(--global-divider-color,#cbd6dd);line-height:1.5;overflow-wrap:anywhere}
#zhu-pubs [hidden]{display:none!important}
#zhu-pubs .zp-filters{display:flex;align-items:stretch;gap:.7rem;flex-wrap:wrap}
#zhu-pubs :is(input,select,button){font:inherit;color:inherit;background:var(--global-bg-color,transparent);border:1px solid var(--line);border-radius:.35rem;padding:.6rem .8rem;min-width:0}
#zhu-pubs input{flex:1 1 15rem}
#zhu-pubs button{cursor:pointer;color:var(--accent)}
#zhu-pubs .zp-summary{font-size:.92rem;margin:.8rem 0 1.2rem;display:flex;justify-content:space-between;gap:.7rem;flex-wrap:wrap}
#zhu-pubs a{color:var(--accent);text-underline-offset:3px}
#zhu-pubs section{display:grid;grid-template-columns:6.4rem minmax(0,1fr);border-top:1px solid var(--line);align-items:start}
#zhu-pubs h2{position:sticky;top:5rem;margin:1.45rem 0 0;color:var(--accent);font-size:1.5rem;font-weight:500}
#zhu-pubs article{padding:1.55rem 0;break-inside:avoid}
#zhu-pubs article+article{border-top:1px solid var(--line)}
#zhu-pubs h3{font-size:1.14rem;line-height:1.4;font-weight:600;margin:0 0 .45rem;text-wrap:pretty}
#zhu-pubs p{font-size:.97rem;margin:.15rem 0;line-height:1.52}
#zhu-pubs .zp-source{font-size:.94rem}
#zhu-pubs .zp-actions{display:flex;gap:.55rem;margin-top:.8rem}
#zhu-pubs .zp-actions a{display:inline-flex;align-items:center;justify-content:center;min-width:3.7rem;padding:.3rem .75rem;border:1px solid currentColor;border-radius:.3rem;font-size:.84rem;font-weight:500;text-decoration:none}
#zhu-pubs .zp-actions a:is(:hover,:focus-visible){background:var(--accent);color:var(--global-bg-color,white);border-color:var(--accent)}
@media(max-width:620px){#zhu-pubs section{display:block}#zhu-pubs h2{position:static;margin:1rem 0 0}#zhu-pubs article{padding:1rem 0 1.3rem}#zhu-pubs input{flex-basis:100%}#zhu-pubs select{flex:1}#zhu-pubs .zp-actions a{min-height:2.3rem}}
@media print{#zhu-pubs .zp-filters,#zhu-pubs .zp-summary,#zhu-pubs .zp-actions{display:none}#zhu-pubs h2{position:static}}
</style>

<div id="zhu-pubs">
<div class="zp-filters" hidden>
<input type="search" aria-label="Search publications" placeholder="Search by title, author, or journal">
<select aria-label="Filter by publication year"><option value="">All years</option><option>2026</option><option>2025</option><option>2024</option><option>2023</option><option>2022</option><option>2021</option><option>2020</option><option>2019</option><option>2018</option><option>2017</option><option>2016</option><option>2014</option></select>
<button type="button">Reset</button>
</div>
<div class="zp-summary"><span role="status" aria-live="polite"></span><a href="https://bit.ly/47IH8OE">Google Scholar ↗</a></div>
<section id="pub-2026">
<h2>2026</h2>
<div>
<article>
<h3>From exposure to creation: Cultivating narrative ownership to reduce stigma</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Communication Research</em>. Advance online publication</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/00936502261478972" aria-label="DOI for From exposure to creation: Cultivating narrative ownership to reduce stigma">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2026 ReadWrite CR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of From exposure to creation: Cultivating narrative ownership to reduce stigma">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for From exposure to creation: Cultivating narrative ownership to reduce stigma">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Storytelling as a bridge: Examining the psychological processes of fictional writing on intergroup understanding</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Group Processes &amp; Intergroup Relations.</em> Advance online publication</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/13684302261475946" aria-label="DOI for Storytelling as a bridge: Examining the psychological processes of fictional writing on intergroup understanding">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2026 Fictional Writing GPIR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Storytelling as a bridge: Examining the psychological processes of fictional writing on intergroup understanding">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Storytelling as a bridge: Examining the psychological processes of fictional writing on intergroup understanding">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>The differential effects of counter-stereotypical portrayal of warmth between racial groups: Behavioral and experimental evidence</h3>
<p><strong>Zhu, X.</strong>, Kim, Y., &amp; Chen, H.</p>
<p class="zp-source"><em>Communication Research.</em> Advance online publication</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/00936502261430969" aria-label="DOI for The differential effects of counter-stereotypical portrayal of warmth between racial groups: Behavioral and experimental evidence">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2026 Counter Stereotypes CR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of The differential effects of counter-stereotypical portrayal of warmth between racial groups: Behavioral and experimental evidence">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for The differential effects of counter-stereotypical portrayal of warmth between racial groups: Behavioral and experimental evidence">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Mapping the information flow within deceptive messages: A test of the IM propositions of IMT2</h3>
<p>Morrison, K., <strong>Zhu, X.</strong>, McCornack, S., Deverell, W., Paik, J., &amp; Nelson-Ichido, J.</p>
<p class="zp-source"><em>Journal of Language and Social Psychology</em>, <em>45</em>(4), 666–684</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0261927X261419847" aria-label="DOI for Mapping the information flow within deceptive messages: A test of the IM propositions of IMT2">DOI</a>
{% assign zp_pdf = '/assets/pdf/Morrison 2026 IMT2 JLSP.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Mapping the information flow within deceptive messages: A test of the IM propositions of IMT2">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Mapping the information flow within deceptive messages: A test of the IM propositions of IMT2">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2025">
<h2>2025</h2>
<div>
<article>
<h3>Revisiting communication infrastructure theory: A meta-analytical approach to understanding the influence of integrated connectedness to a neighborhood storytelling network</h3>
<p>Kim, Y., Kim, Y.C., &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Communication Research</em>. Advance online publication</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/00936502251403310" aria-label="DOI for Revisiting communication infrastructure theory: A meta-analytical approach to understanding the influence of integrated connectedness to a neighborhood storytelling network">DOI</a>
{% assign zp_pdf = '/assets/pdf/Kim 2025 CIT  CR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Revisiting communication infrastructure theory: A meta-analytical approach to understanding the influence of integrated connectedness to a neighborhood storytelling network">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Revisiting communication infrastructure theory: A meta-analytical approach to understanding the influence of integrated connectedness to a neighborhood storytelling network">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Mitigating identity threat in health messaging: A social identity complexity perspective</h3>
<p><strong>Zhu, X.</strong>, &amp; Kim, Y.</p>
<p class="zp-source"><em>Health Communication</em>, <em>40</em>(4). 608–619</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10410236.2024.2358275" aria-label="DOI for Mitigating identity threat in health messaging: A social identity complexity perspective">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2025 Identity Threat HC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Mitigating identity threat in health messaging: A social identity complexity perspective">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Mitigating identity threat in health messaging: A social identity complexity perspective">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Stigmatizing communication and mental health</h3>
<p><strong>Zhu, X.</strong>, Smith, R. A., Osoro, R. A.</p>
<p class="zp-source">In <em>The Handbook of Mental Health Communication</em>. Wiley</p>
<div class="zp-actions"><a href="https://doi.org/10.1002/9781394179909.ch20" aria-label="DOI for Stigmatizing communication and mental health">DOI</a>
{% assign zp_pdf = '/assets/pdf/2025-mental-health-stigma.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Stigmatizing communication and mental health">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Stigmatizing communication and mental health">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2024">
<h2>2024</h2>
<div>
<article>
<h3>Reducing prejudice through narrative writing: The effects of contact type and linguistic authenticity</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Journal of Language and Social Psychology</em>, <em>43</em>(5–6), 562–591</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0261927X241291025" aria-label="DOI for Reducing prejudice through narrative writing: The effects of contact type and linguistic authenticity">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2024 Storytelling JLSP.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Reducing prejudice through narrative writing: The effects of contact type and linguistic authenticity">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Reducing prejudice through narrative writing: The effects of contact type and linguistic authenticity">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Racial disparities in medical crowdfunding: The role of sharing disparity and humanizing narratives</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Health Communication</em>, <em>39</em>(12), 2850–2861</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10410236.2023.2289765" aria-label="DOI for Racial disparities in medical crowdfunding: The role of sharing disparity and humanizing narratives">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2024 Medical Crowdfunding HC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Racial disparities in medical crowdfunding: The role of sharing disparity and humanizing narratives">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Racial disparities in medical crowdfunding: The role of sharing disparity and humanizing narratives">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Extending the theory of normative social behavior: Collective norms, opinion leadership, and masking during the COVID-19 pandemic</h3>
<p><strong>Zhu, X.</strong>, Carpenter, C. J., Smith, R. A., Myrick, J. G., Martin, M. A., Lennon, R. P., Small, M. L., &amp; Data4Action Research Group</p>
<p class="zp-source"><em>Health Communication</em>, <em>39</em>(1), 49–61</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10410236.2022.2152964" aria-label="DOI for Extending the theory of normative social behavior: Collective norms, opinion leadership, and masking during the COVID-19 pandemic">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2024 Opinion Leader Norm HC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Extending the theory of normative social behavior: Collective norms, opinion leadership, and masking during the COVID-19 pandemic">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Extending the theory of normative social behavior: Collective norms, opinion leadership, and masking during the COVID-19 pandemic">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Liked and shared tweets during the pandemic: The relationship between intrinsic message features and (mis) information engagement</h3>
<p>Lee, J., Kim, Y., &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Behaviour &amp; Information Technology</em>, <em>43</em>(8), 1596–1613</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/0144929X.2023.2222192" aria-label="DOI for Liked and shared tweets during the pandemic: The relationship between intrinsic message features and (mis) information engagement">DOI</a>
{% assign zp_pdf = '/assets/pdf/Lee 2024 Information Diffusion BIT.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Liked and shared tweets during the pandemic: The relationship between intrinsic message features and (mis) information engagement">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Liked and shared tweets during the pandemic: The relationship between intrinsic message features and (mis) information engagement">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2023">
<h2>2023</h2>
<div>
<article>
<h3>Mapping linguistic shifts during psychological coping with the COVID-19 pandemic</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Journal of Language and Social Psychology</em>, <em>42</em>(2), 203–216</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0261927X221116335" aria-label="DOI for Mapping linguistic shifts during psychological coping with the COVID-19 pandemic">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2023 Language Coping JLSP.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Mapping linguistic shifts during psychological coping with the COVID-19 pandemic">PDF</a>
{% else %}
<a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9309588/pdf/" aria-label="PDF of Mapping linguistic shifts during psychological coping with the COVID-19 pandemic">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Different politics, different realities? The structure of partisan sensemaking about COVID-19</h3>
<p>Cruz, S., <strong>Zhu, X.</strong>, Smith, R. A., Dillard, J. P., Shen, L., &amp; Tian, X.</p>
<p class="zp-source"><em>Negotiation and Conflict Management Research</em>, <em>16</em>(4), 320–343</p>
<div class="zp-actions"><a href="https://doi.org/10.34891/dsh4-sc82" aria-label="DOI for Different politics, different realities? The structure of partisan sensemaking about COVID-19">DOI</a>
{% assign zp_pdf = '/assets/pdf/Cruz 2023 Language Network NCMR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Different politics, different realities? The structure of partisan sensemaking about COVID-19">PDF</a>
{% else %}
<a href="https://ncmr.lps.library.cmu.edu/article/668/galley/548/download/" aria-label="PDF of Different politics, different realities? The structure of partisan sensemaking about COVID-19">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Longitudinal study of an emerging COVID-19 stigma: Media exposure, danger appraisal, and stress</h3>
<p>Smith, R. A., <strong>Zhu, X.</strong>, Martin, M. A., Myrick, J. G., Lennon, R. P., Small, M. L., Van Scoy, L. J., &amp; Data4Action Research Group.</p>
<p class="zp-source"><em>Stigma and Health, 8</em>(1), 12–20</p>
<div class="zp-actions"><a href="https://doi.org/10.1037/sah0000359" aria-label="DOI for Longitudinal study of an emerging COVID-19 stigma: Media exposure, danger appraisal, and stress">DOI</a>
{% assign zp_pdf = '/assets/pdf/Smith 2023 Longitudinal Stigma SH.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Longitudinal study of an emerging COVID-19 stigma: Media exposure, danger appraisal, and stress">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Longitudinal study of an emerging COVID-19 stigma: Media exposure, danger appraisal, and stress">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Short-and mid-term forecasting of pan-Arctic sea ice volume using variational mode decomposition and bidirectional long short-term memory</h3>
<p>Ahajjam, A., Putkonen, J., Pasch, T. J., &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Geosciences</em>, <em>13</em>(12), 370</p>
<div class="zp-actions"><a href="https://doi.org/10.3390/geosciences13120370" aria-label="DOI for Short-and mid-term forecasting of pan-Arctic sea ice volume using variational mode decomposition and bidirectional long short-term memory">DOI</a>
{% assign zp_pdf = '/assets/pdf/Ahajjam 2023 Arctic Forecasting GS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Short-and mid-term forecasting of pan-Arctic sea ice volume using variational mode decomposition and bidirectional long short-term memory">PDF</a>
{% else %}
<a href="https://www.mdpi.com/2076-3263/13/12/370/pdf" aria-label="PDF of Short-and mid-term forecasting of pan-Arctic sea ice volume using variational mode decomposition and bidirectional long short-term memory">PDF</a>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2022">
<h2>2022</h2>
<div>
<article>
<h3>Environmental monitoring for Arctic resiliency and sustainability: An integrated approach with topic modeling and network analysis</h3>
<p><strong>Zhu, X.</strong>, Pasch, T. J., Ahajjam, M. A., &amp; Bergstrom, A.</p>
<p class="zp-source"><em>Sustainability</em>, <em>14</em>(24), 16493</p>
<div class="zp-actions"><a href="https://doi.org/10.3390/su142416493" aria-label="DOI for Environmental monitoring for Arctic resiliency and sustainability: An integrated approach with topic modeling and network analysis">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2022 Language Network SUS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Environmental monitoring for Arctic resiliency and sustainability: An integrated approach with topic modeling and network analysis">PDF</a>
{% else %}
<a href="https://www.mdpi.com/2071-1050/14/24/16493/pdf" aria-label="PDF of Environmental monitoring for Arctic resiliency and sustainability: An integrated approach with topic modeling and network analysis">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Proximal language predicts crowdfunding success: Behavioral and experimental evidence</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Computers in Human Behavior</em>, <em>131</em>, 107213</p>
<div class="zp-actions"><a href="https://doi.org/10.1016/j.chb.2022.107213" aria-label="DOI for Proximal language predicts crowdfunding success: Behavioral and experimental evidence">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2022 Proximal Language CIB.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Proximal language predicts crowdfunding success: Behavioral and experimental evidence">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Proximal language predicts crowdfunding success: Behavioral and experimental evidence">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>A meta-analysis of weight stigma and health behaviors</h3>
<p><strong>Zhu, X.</strong>, Smith, R. A., &amp; Gibbens-Buteau, E.</p>
<p class="zp-source"><em>Stigma and Health, 7</em>(1),<em> </em>1–13</p>
<div class="zp-actions"><a href="https://doi.org/10.1037/sah0000352" aria-label="DOI for A meta-analysis of weight stigma and health behaviors">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2022 stigma meta_analysis SH.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of A meta-analysis of weight stigma and health behaviors">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for A meta-analysis of weight stigma and health behaviors">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Validating the two-factor model of the gambling functional assessment – Revised in a mainland Chinese sample</h3>
<p>Tom, K., <strong>Zhu, X.</strong>, Liu, H. Y., &amp; Weatherly, J.</p>
<p class="zp-source"><em>Journal of Gambling Issues</em></p>
<div class="zp-actions"><a href="https://doi.org/10.4309/APNF9098" aria-label="DOI for Validating the two-factor model of the gambling functional assessment – Revised in a mainland Chinese sample">DOI</a>
{% assign zp_pdf = '/assets/pdf/Tom 2022 Gambling Measure JBI.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Validating the two-factor model of the gambling functional assessment – Revised in a mainland Chinese sample">PDF</a>
{% else %}
<a href="https://cdspress.ca/wp-content/uploads/2022/12/JGI-Jun-22-RES-431.R2_Two-Factor.pdf" aria-label="PDF of Validating the two-factor model of the gambling functional assessment – Revised in a mainland Chinese sample">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Diffusion of innovations model</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source">In <em>The International Encyclopedia of Health Communication</em>. Wiley</p>
<div class="zp-actions"><a href="https://doi.org/10.1002/9781119678816.iehc0770" aria-label="DOI for Diffusion of innovations model">DOI</a>
{% assign zp_pdf = '/assets/pdf/2022-diffusion-model.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Diffusion of innovations model">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Diffusion of innovations model">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2021">
<h2>2021</h2>
<div>
<article>
<h3>Standing out while fitting in: Examining linguistic choices by boundary spanners</h3>
<p><strong>Zhu, X.</strong> &amp; Smith, R. A.</p>
<p class="zp-source"><em>Communication Monographs</em>, <em>88</em>(4), 418–439</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/03637751.2020.1860243" aria-label="DOI for Standing out while fitting in: Examining linguistic choices by boundary spanners">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2021 Boundary Spanners Language CM.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Standing out while fitting in: Examining linguistic choices by boundary spanners">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Standing out while fitting in: Examining linguistic choices by boundary spanners">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Stigma, communication, and health</h3>
<p><strong>Zhu, X.</strong>, &amp; Smith, R. A.</p>
<p class="zp-source">In <em>Routledge Handbook of Health Communication</em> (3rd edition, pp. 77–90). Routledge</p>
<div class="zp-actions"><a href="https://doi.org/10.4324/9781003043379-8" aria-label="DOI for Stigma, communication, and health">DOI</a>
{% assign zp_pdf = '/assets/pdf/2021-stigma-communication-health.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Stigma, communication, and health">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Stigma, communication, and health">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2020">
<h2>2020</h2>
<div>
<article>
<h3>Understanding the structure of risk belief systems concerning drone delivery: A network analysis</h3>
<p><strong>Zhu, X.</strong>, Pasch, T., &amp; Bergstrom, A.</p>
<p class="zp-source"><em>Technology in Society, 62,</em> 101262</p>
<div class="zp-actions"><a href="https://doi.org/10.1016/j.techsoc.2020.101262" aria-label="DOI for Understanding the structure of risk belief systems concerning drone delivery: A network analysis">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2020 Belief Network TIS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Understanding the structure of risk belief systems concerning drone delivery: A network analysis">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Understanding the structure of risk belief systems concerning drone delivery: A network analysis">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Do messages spread widely also diffuse fast? Examining the effects of message characteristics on health information diffusion</h3>
<p><strong>Zhu, X.</strong>, Kim, Y., &amp; Park, H.</p>
<p class="zp-source"><em>Computers in Human Behavior, 103</em>, 37–47</p>
<div class="zp-actions"><a href="https://doi.org/10.1016/j.chb.2019.09.006" aria-label="DOI for Do messages spread widely also diffuse fast? Examining the effects of message characteristics on health information diffusion">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2020 Message Diffusion Speed CIH.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Do messages spread widely also diffuse fast? Examining the effects of message characteristics on health information diffusion">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Do messages spread widely also diffuse fast? Examining the effects of message characteristics on health information diffusion">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2019">
<h2>2019</h2>
<div>
<article>
<h3>Segmenting the public&#x27;s risk beliefs about drone delivery: A belief system approach</h3>
<p><strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Telematics and Informatics, 40</em>, 27–40</p>
<div class="zp-actions"><a href="https://doi.org/10.1016/j.tele.2019.05.007" aria-label="DOI for Segmenting the public&#x27;s risk beliefs about drone delivery: A belief system approach">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2019 Risk Network TI.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Segmenting the public&#x27;s risk beliefs about drone delivery: A belief system approach">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Segmenting the public&#x27;s risk beliefs about drone delivery: A belief system approach">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Do people who identify as popular become popular in a new network? A 9-month longitudinal network analysis</h3>
<p>Carpenter, C., <strong>Zhu, X.</strong>, &amp; Smith, R. A.</p>
<p class="zp-source"><em>Journal of Social Structure, 20</em>, 1–24</p>
<div class="zp-actions"><a href="https://doi.org/10.21307/joss-2019-001" aria-label="DOI for Do people who identify as popular become popular in a new network? A 9-month longitudinal network analysis">DOI</a>
{% assign zp_pdf = '/assets/pdf/Carpenter 2019 Opinion Leaders JSS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Do people who identify as popular become popular in a new network? A 9-month longitudinal network analysis">PDF</a>
{% else %}
<a href="https://commons.und.edu/cgi/viewcontent.cgi?article=1002&amp;context=comm-fac" aria-label="PDF of Do people who identify as popular become popular in a new network? A 9-month longitudinal network analysis">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Understanding the effects of stigma messages: Danger appraisal and message judgments</h3>
<p>Smith, R. A., <strong>Zhu, X.</strong>, &amp; Fink, E. L.</p>
<p class="zp-source"><em>Health Communication, 34</em>, 424–436</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10410236.2017.1405487" aria-label="DOI for Understanding the effects of stigma messages: Danger appraisal and message judgments">DOI</a>
{% assign zp_pdf = '/assets/pdf/Smith 2019 Stigma HC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Understanding the effects of stigma messages: Danger appraisal and message judgments">PDF</a>
{% else %}
<a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6172153/pdf/" aria-label="PDF of Understanding the effects of stigma messages: Danger appraisal and message judgments">PDF</a>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2018">
<h2>2018</h2>
<div>
<article>
<h3>Understanding information sharing about rare diseases: An evaluation of the NIH&#x27;s website on AATD</h3>
<p><strong>Zhu, X.</strong>, Smith, R. A., Parrott, R. L., &amp; Worthington, A. K.</p>
<p class="zp-source"><em>Journal of Communication in Healthcare, 1</em>1, 128–139</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/17538068.2018.1453434" aria-label="DOI for Understanding information sharing about rare diseases: An evaluation of the NIH&#x27;s website on AATD">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2018 Information Sharing JCH.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Understanding information sharing about rare diseases: An evaluation of the NIH&#x27;s website on AATD">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Understanding information sharing about rare diseases: An evaluation of the NIH&#x27;s website on AATD">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Integrating models of diffusion and behavior to predict innovation adoption, maintenance, and social diffusion</h3>
<p>Smith, R. A., Kim, Y., <strong>Zhu, X.</strong>, Doudou, D. T., Sternberg, E. D., &amp; Thomas, M. B.</p>
<p class="zp-source"><em>Journal of Health Communication, 23</em>(3), 264–271</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10810730.2018.1434259" aria-label="DOI for Integrating models of diffusion and behavior to predict innovation adoption, maintenance, and social diffusion">DOI</a>
{% assign zp_pdf = '/assets/pdf/Smith 2018 Information Diffusion JoHC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Integrating models of diffusion and behavior to predict innovation adoption, maintenance, and social diffusion">PDF</a>
{% else %}
<a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6176755/pdf/" aria-label="PDF of Integrating models of diffusion and behavior to predict innovation adoption, maintenance, and social diffusion">PDF</a>
{% endif %}
</div>
</article>
<article>
<h3>Investigating married adults’ communal coping with genetic health risk and perceived discrimination</h3>
<p>Smith, R. A., Sillars, A., Chestnut, R. &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Communication Monographs, 85</em>, 181–202</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/03637751.2017.1404618" aria-label="DOI for Investigating married adults’ communal coping with genetic health risk and perceived discrimination">DOI</a>
{% assign zp_pdf = '/assets/pdf/Smith 2018 Genetic Stigma CM.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Investigating married adults’ communal coping with genetic health risk and perceived discrimination">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Investigating married adults’ communal coping with genetic health risk and perceived discrimination">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Investigating an intervention’s causal story: Mediation analysis using a factorial experiment and multiple mediators</h3>
<p>Smith, R. A., Coffman, D. L., &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source">In <em>Optimization of Behavioral, Biobehavioral, and Biomedical Interventions: Advanced Topics</em> (pp. 269–294). Springer</p>
<div class="zp-actions"><a href="https://doi.org/10.1007/978-3-319-91776-4_8" aria-label="DOI for Investigating an intervention’s causal story: Mediation analysis using a factorial experiment and multiple mediators">DOI</a>
{% assign zp_pdf = '/assets/pdf/2018-mediation-analysis.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Investigating an intervention’s causal story: Mediation analysis using a factorial experiment and multiple mediators">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Investigating an intervention’s causal story: Mediation analysis using a factorial experiment and multiple mediators">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Advice communication in cyberspace</h3>
<p>Feng, B., <strong>Zhu, X.</strong>, &amp; Zhou Malloch, Y.</p>
<p class="zp-source">In <em>The Oxford Handbook of Advice</em> (pp. 363–380). Oxford University Press</p>
<div class="zp-actions"><a href="https://doi.org/10.1093/oxfordhb/9780190630188.013.17" aria-label="DOI for Advice communication in cyberspace">DOI</a>
{% assign zp_pdf = '/assets/pdf/2018-advice-cyberspace.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Advice communication in cyberspace">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Advice communication in cyberspace">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2017">
<h2>2017</h2>
<div>
<article>
<h3>Belonging: The influence of genetic stigma and ingroup cognitions on labeled people’s communication strategies, support networks, and stress</h3>
<p><strong>Zhu, X.</strong>, Smith. R. A., &amp; Parrott, R. L</p>
<p class="zp-source"><em>Journal of Applied Communication Research, 45</em>, 179–198</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/00909882.2017.1288292" aria-label="DOI for Belonging: The influence of genetic stigma and ingroup cognitions on labeled people’s communication strategies, support networks, and stress">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2017 Stigma JACR.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Belonging: The influence of genetic stigma and ingroup cognitions on labeled people’s communication strategies, support networks, and stress">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Belonging: The influence of genetic stigma and ingroup cognitions on labeled people’s communication strategies, support networks, and stress">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Understanding the public’s intentions to purchase and to persuade others to purchase antibiotic-free meat</h3>
<p>Smith, R. A., <strong>Zhu, X.</strong>, Shartle, K., Glick, L., &amp; M’ikanatha, N. M.</p>
<p class="zp-source"><em>Health Communication, 32</em>, 945–953</p>
<div class="zp-actions"><a href="https://doi.org/10.1080/10410236.2016.1196415" aria-label="DOI for Understanding the public’s intentions to purchase and to persuade others to purchase antibiotic-free meat">DOI</a>
{% assign zp_pdf = '/assets/pdf/Smith 2017 Opinion Leader HC.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Understanding the public’s intentions to purchase and to persuade others to purchase antibiotic-free meat">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Understanding the public’s intentions to purchase and to persuade others to purchase antibiotic-free meat">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Mediated communication</h3>
<p><strong>Zhu, X.</strong>, Brinker, D. L., &amp; MacGeorge, E. M.</p>
<p class="zp-source">In <em>Contemporary communication theory</em> (2nd ed., pp. 45–89). Kendall Hunt</p>
<div class="zp-actions">
{% assign zp_pdf = '/assets/pdf/2017-mediated-communication.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Mediated communication">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Mediated communication">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2016">
<h2>2016</h2>
<div>
<article>
<h3>Advancing research on the spread of stigmatizing beliefs with insights from rumor transmission</h3>
<p><strong>Zhu, X.</strong>, &amp; Smith, R. A.</p>
<p class="zp-source"><em>American Behavioral Scientist, 60</em>, 1342–1361</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0002764216657382" aria-label="DOI for Advancing research on the spread of stigmatizing beliefs with insights from rumor transmission">DOI</a>
{% assign zp_pdf = '/assets/pdf/Zhu 2016 Stigma Diffusion ABS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Advancing research on the spread of stigmatizing beliefs with insights from rumor transmission">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Advancing research on the spread of stigmatizing beliefs with insights from rumor transmission">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Fighting back: Innercity community responses to nutritional stigma</h3>
<p>Xu, X., <strong>Zhu, X.</strong>, &amp; Bresnahan, M. J.</p>
<p class="zp-source"><em>American Behavioral Scientist, 60</em>, 1306–1321</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0002764216657380" aria-label="DOI for Fighting back: Innercity community responses to nutritional stigma">DOI</a>
{% assign zp_pdf = '/assets/pdf/Xu 2016 Inner City Stigma ABS.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Fighting back: Innercity community responses to nutritional stigma">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Fighting back: Innercity community responses to nutritional stigma">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Why is the vegan line in the dining hall always the shortest? Understanding vegan stigma</h3>
<p>Bresnahan, M. J., Zhuang, J. &amp; <strong>Zhu, X.</strong></p>
<p class="zp-source"><em>Stigma and Health, 1</em>, 3–15</p>
<div class="zp-actions"><a href="https://doi.org/10.1037/sah0000011" aria-label="DOI for Why is the vegan line in the dining hall always the shortest? Understanding vegan stigma">DOI</a>
{% assign zp_pdf = '/assets/pdf/Bresnahan 2016 Vegan Stigma SH.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Why is the vegan line in the dining hall always the shortest? Understanding vegan stigma">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Why is the vegan line in the dining hall always the shortest? Understanding vegan stigma">PDF</button>
{% endif %}
</div>
</article>
<article>
<h3>Stigma and health/risk communication</h3>
<p>Smith, R. A., <strong>Zhu, X.</strong>, &amp; Quesnell, M. N.</p>
<p class="zp-source">In <em>Oxford research encyclopedia of communication: Health and risk message design and processing</em> (pp. 1–33). Oxford University Press</p>
<div class="zp-actions"><a href="https://doi.org/10.1093/acrefore/9780190228613.013.96" aria-label="DOI for Stigma and health/risk communication">DOI</a>
{% assign zp_pdf = '/assets/pdf/2016-stigma-risk-communication.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Stigma and health/risk communication">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Stigma and health/risk communication">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
<section id="pub-2014">
<h2>2014</h2>
<div>
<article>
<h3>Information Manipulation Theory 2 (IMT2): Explicating the cognitive architecture underlying deceptive discourse production</h3>
<p>McCornack, S. A., Morrison, K., Paik, J. E., <strong>Zhu, X.</strong>, &amp; Wisner, A.</p>
<p class="zp-source"><em>Journal of Language and Social Psychology, 33</em>, 348–377</p>
<div class="zp-actions"><a href="https://doi.org/10.1177/0261927X14534656" aria-label="DOI for Information Manipulation Theory 2 (IMT2): Explicating the cognitive architecture underlying deceptive discourse production">DOI</a>
{% assign zp_pdf = '/assets/pdf/McCornack 2014 IMT2 JLSP.pdf' %}
{% assign zp_key = zp_pdf | downcase | remove: ' ' %}
{% assign zp_match = nil %}
{% for zp_path in zp_files %}
{% assign zp_candidate = zp_path | downcase | remove: ' ' %}
{% if zp_candidate == zp_key %}{% assign zp_match = zp_path %}{% break %}{% endif %}
{% endfor %}
{% if zp_match %}
<a href="{{ zp_match | relative_url | escape }}" aria-label="PDF of Information Manipulation Theory 2 (IMT2): Explicating the cognitive architecture underlying deceptive discourse production">PDF</a>
{% else %}
<button type="button" disabled title="PDF unavailable" aria-label="PDF unavailable for Information Manipulation Theory 2 (IMT2): Explicating the cognitive architecture underlying deceptive discourse production">PDF</button>
{% endif %}
</div>
</article>
</div>
</section>
</div>

<script>
(function () {
  const root = document.getElementById('zhu-pubs');
  const search = root.querySelector('input');
  const year = root.querySelector('select');
  const normalize = s => s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[’']/g,'');
  function filter() {
    let count = 0;
    const words = normalize(search.value.trim()).split(/\s+/);
    root.querySelectorAll('section').forEach(section => {
      const y = section.querySelector('h2').textContent;
      let visible = 0;
      section.querySelectorAll('article').forEach(item => {
        const text = normalize(y + ' ' + item.textContent + ' ' + (item.querySelector('a[href^="https://doi.org"]')?.href || ''));
        item.hidden = (year.value !== '' && year.value !== y) || !words.every(word => text.includes(word));
        if (!item.hidden) visible++;
      });
      section.hidden = visible === 0;
      count += visible;
    });
    root.querySelector('[role="status"]').textContent = count ? count + (count === 1 ? ' publication' : ' publications') : 'No matches. Try a different search or year.';
  }
  search.addEventListener('input', filter);
  year.addEventListener('change', filter);
  root.querySelector('button').addEventListener('click', () => {
    year.value = search.value = '';
    filter();
    search.focus();
  });
  root.querySelector('.zp-filters').hidden = false;
  filter();
})();
</script>
