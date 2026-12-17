---
title: "News"
permalink: /news/
author_profile: true
---

{% assign news = site.data.news | sort: "date" | reverse %}
{% for item in news -%}
- **{{ item.date | date: "%b %Y" }}:** {{ item.text }}
{% endfor %}
