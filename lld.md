---
title: Low‑Level Design
layout: page
permalink: /lld/
---
Patterns, class diagrams, and code sketches.

<ul>
{%- for item in site.lld -%}
  <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
{%- endfor -%}
</ul>
