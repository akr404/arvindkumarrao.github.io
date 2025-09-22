---
title: Home
layout: default
---
Welcome! This is my notebook for **System Design**, **Algorithms (DSA)**, **Low‑Level Design**, and **Papers** summaries.

### Recent posts
<ul>
{%- for post in site.posts limit:8 -%}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <span class="meta"> — {{ post.date | date: "%b %d, %Y" }}</span>
  </li>
{%- endfor -%}
</ul>

> Tip: add new posts under `_posts/` as `YYYY-MM-DD-title.md`.
