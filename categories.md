---
layout: page
title: 分类
permalink: /categories/
---

按分类浏览文章。

{% assign categories = site.categories | sort %}
{% assign uncategorized = 0 %}
{% for post in site.posts %}{% if post.categories == empty %}{% assign uncategorized = uncategorized | plus: 1 %}{% endif %}{% endfor %}

{% if site.posts == empty %}
暂无文章。
{% endif %}

{% for category in categories %}
## {{ category[0] | escape }}（{{ category[1].size }}）

{% for post in category[1] %}
[{{ post.title | escape }}]({{ post.url | relative_url }}) · {{ post.date | date: "%Y-%m-%d" }}

{% endfor %}
{% endfor %}

{% if uncategorized > 0 %}
## 未分类（{{ uncategorized }}）

{% for post in site.posts %}{% if post.categories == empty %}
[{{ post.title | escape }}]({{ post.url | relative_url }}) · {{ post.date | date: "%Y-%m-%d" }}

{% endif %}{% endfor %}
{% endif %}
