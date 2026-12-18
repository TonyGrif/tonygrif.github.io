---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
I am a PhD candidate at Old Dominion University, where I am pursuing doctorate in
Computer Engineering after earning my Masters’s degree in Data Science
and Bachelor's degree in Computer Science from the same institution.
My current academic interests center on phase space reconstruction and physics-informed neural networks
where I focus on leveraging machine learning to tackle complex challenges relating to accelerator physics.

As I continue my studies, I am eager to deepen my expertise in predictive modeling, machine learning,
and computational simulations, while working on impactful projects in data science for physics.

<!-- TODO: put my own research passions into own page -->
<!-- TODO: make reference to being part of Qianqian research group -->

I am a part of Dr. Qianqian Su's research group. You can read more about us [here](https://xpsqq.github.io/qianqiansu/).

## News

{% assign news = site.data.news | sort: "date" | reverse %}
{% for item in news limit:5 -%}
- **{{ item.date | date: "%b %Y" }}:** {{ item.text }}
{% endfor %}

[See All News](/news/)

## Resume

<object data="../files/resume.pdf" width="1000" height="1000" type="application/pdf"></object>
