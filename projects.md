---
layout: base.liquid
title: Projects
description: Various Passion Projects in Field of Computer Science and Cybersecurity
permalink: /projects/
---

# Projects

What I've been building in computer science and cybersecurity, and where each one currently stands. Percentages are my own estimate of how close a project is to the goal I set for it — not a promise.

{% assign sorted = collections.project | sort: "date" | reverse %}
{% for project in sorted %}
<article class="project-card">
  <h2><a href="{{ project.url | url }}">{{ project.data.title }}</a></h2>
  {% if project.data.status %}
    <p><span class="status status-{{ project.data.status | downcase }}">{{ project.data.status }}</span></p>
  {% endif %}
  <p>{{ project.data.description }}</p>
  {% if project.data.progress %}
    <div class="progress">
      <div class="progress-label">
        <small>Progress</small>
        <small>{{ project.data.progress }}%</small>
      </div>
      <progress value="{{ project.data.progress }}" max="100">{{ project.data.progress }}%</progress>
    </div>
  {% endif %}
  <small>
    Updated {{ project.date | date: "%B %e, %Y" }}
    {% if project.data.technologies %} &middot; {{ project.data.technologies }}{% endif %}
  </small>
</article>
{% endfor %}

{% if collections.project.size == 0 %}
<p><em>No projects yet.</em></p>
{% endif %}
