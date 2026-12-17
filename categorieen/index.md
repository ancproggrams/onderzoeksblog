---
layout: page
title: Categorieën
permalink: /categorieen/
---

{% assign cats = "Simulaties|Publieke data|Theorie|Opzet" | split: "|" %}
{% for c in cats %}
<h2 id="{{ c | slugify }}">{{ c }}</h2>
{% assign lijst = site.posts | where_exp: "p", "p.categories contains c" %}
{% if lijst.size == 0 %}<p>Nog geen posts.</p>{% else %}{% include postlist.html posts=lijst %}{% endif %}
{% endfor %}
