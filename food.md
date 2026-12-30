---
layout: default
title: food
---
# food

<ul class="post-list">
{% for post in site.categories.food %}
<li><a href="{{ post.url }}">{{ post.title }}</a><time>{{ post.date | date: "%Y-%m-%d" }}</time></li>
{% endfor %}
</ul>
{% if site.categories.food.size == nil %}<p class="empty">coming soon.</p>{% endif %}
