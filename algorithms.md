---
title: Algorithms
layout: page
permalink: /algorithms/
---
DSA notes and practice problems.

<ul>
{%- for item in site.algorithms -%}
  <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
{%- endfor -%}
</ul>
