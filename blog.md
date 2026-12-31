---
layout: page
title: Blog
permalink: /blog/
---

# Tech Blog

Notes, experiments, and thoughts on Machine Learning, LLMs, Optimization, and Applied AI.

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})
<span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}{% if post.categories %} · {{ post.categories | join: ", " }}{% endif %}</span>

{{ post.excerpt | strip_html | truncatewords: 40 }}

{% endfor %}