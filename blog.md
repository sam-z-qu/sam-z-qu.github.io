---
title: Blog
permalink: /blog/
---

# Blog

<ul class="papers">
{% for post in site.posts %}
<li>
<p class="paper-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></p>
<p class="paper-meta">{{ post.date | date: "%B %-d, %Y" }}</p>
</li>
{% else %}
<li><p class="paper-meta">No posts yet.</p></li>
{% endfor %}
</ul>
