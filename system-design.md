---
title: System Design
layout: page
permalink: /system-design/
---
Notes, designs, and interviews prep.

<ul>
{%- for item in site.system_design -%}
  <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
{%- endfor -%}
</ul>
