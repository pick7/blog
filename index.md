---
layout: default
title: 首页
---

<div class="container">
  <div class="hero">
    <h1>Pick7's Notes</h1>
    <p>学习笔记 · 知识整理 · 持续更新</p>
  </div>

  <div class="notes-grid">
    {% assign sorted_notes = site.notes | sort: 'date' | reverse %}
    {% for note in sorted_notes %}
    <a href="{{ note.url | relative_url }}" class="note-card">
      <h2>{{ note.title }}</h2>
      <div class="note-meta">{{ note.date | date: "%Y-%m-%d" }}</div>
      <div class="note-excerpt">{{ note.excerpt | strip_html | truncatewords: 40 }}</div>
      {% if note.tags %}
      <div class="note-tags">
        {% for tag in note.tags %}
        <span class="tag">{{ tag }}</span>
        {% endfor %}
      </div>
      {% endif %}
    </a>
    {% endfor %}
  </div>
</div>
