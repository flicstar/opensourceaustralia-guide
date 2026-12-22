---
layout: category
category: open-hardware
title: Open hardware
permalink: /open-hardware
research_backlog_anchor: open-hardware
---

{% assign entries = site.data.category_data["open-hardware"] %}

{% assign group = entries | sort_natural: "slug" %}
{% for entry in group %}
  {% include directory-entry.html entry=entry %}
{% endfor %}