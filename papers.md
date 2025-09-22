---
title: Papers
layout: page
permalink: /papers/
---
A running log of papers I've read and notes.

<ul>
{%- for item in site.papers -%}
  <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
{%- endfor -%}
</ul>
