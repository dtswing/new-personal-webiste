---
layout: default
title: thoughts
---
# thoughts

<ul class="post-list">
{% for post in site.categories.thoughts %}
<li><a href="{{ post.url }}">{{ post.title }}</a><time>{{ post.date | date: "%Y-%m-%d" }}</time></li>
{% endfor %}
</ul>
{% if site.categories.thoughts.size == nil %}<p class="empty">coming soon.</p>{% endif %}
