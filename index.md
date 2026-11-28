---
layout: default
title: Blog posts about side projects involving code
---
{% for post in site.posts %}
# [{{ post.title }}]({{ post.url | relative_url }})

Posted on {{ post.date | date: "%d %b %Y" }}
{% endfor %}
