---
layout: page
title: Blog 612
permalink: /blog/
---

# Welcome to the Tech Blog 612

Notes and thoughts on **Applied AI**, **Machine Learning**, **Data Science & Business Analytics**, **Computer Networks**, **IoT**, **Cloud Computing**, **Data Center Networks**, **Software Engineering**, and **Future Technology**.

Notes, experiments, and thoughts on Machine Learning, LLMs, Optimization, and Applied AI.

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})
<span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}{% if post.categories %} · {{ post.categories | join: ", " }}{% endif %}</span>

{{ post.excerpt | strip_html | truncatewords: 40 }}

{% endfor %}
