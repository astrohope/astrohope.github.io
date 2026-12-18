---
permalink: /research/
title: "Research"
layout: archive
author_profile: false
---

{% comment %}
  Each project is a file in the _research folder. To add one, copy an existing
  file, change the text, and set "order" (1 = top of the page).
{% endcomment %}

<style>
  /* Same centered, full-width column as the CV page (see _includes/cv-template.html) */
  .archive { width: 80%; margin: 0 auto; float: none; padding-right: 0; }
  @media (min-width: 80em) { .archive { width: 70%; } }
  @media (max-width: 47.9375em) { .archive { width: 100%; } }
</style>

<div class="cv-container research-list">
<p>My research sits between cosmology and the instruments that make cosmological measurements possible. Each entry below summarizes a project and my part in it, with links for further reading.</p>
{%- assign entries = site.research | sort: "order" %}
{%- for entry in entries -%}
{% include research-entry.html entry=entry %}
{%- endfor -%}
</div>
