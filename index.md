---
layout: home
title: Home
---

# Hi, I'm S33mi 👋

Data enthusiast & Independent Researcher focused on **Machine Learning**, **Deep Learning**, **LLMs**, **Optimization**, and **Applied AI**.

I turn past work into open, reproducible projects — one notebook, simulation, and experiment at a time.

### Featured Projects
- **[ContentPilot AI](https://github.com/S33mi/ContentPilot-AI-Gemini-XPRIZE)** – AI content agent for small businesses (Gemini XPRIZE)
- **[Modern AI & LLM Journey](https://github.com/S33mi/modern-ai-llm-journey)** – From classical ML to Transformers, fine-tuning, RAG & agents
- **[Machine Learning Journey](https://github.com/S33mi/machine-learning-journey)** – Coursework implementations & experiments
- **[Paper Reimplementations](https://github.com/S33mi/paper-reimplementations)** – Reproducing research papers

→ [Full GitHub profile](https://github.com/S33mi)

### Latest from the Blog
{% for post in site.posts limit:5 %}
- [{{ post.title }}]({{ post.url | relative_url }}) <span class="post-date">{{ post.date | date: "%b %-d, %Y" }}</span>
{% endfor %}

[View all posts →]({{ '/blog/' | relative_url }})
