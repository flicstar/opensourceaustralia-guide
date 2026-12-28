---
layout: category
category: open-culture
title: "Open culture"
data_file: _data/category_data/open-culture.yml
permalink: /open-culture
description: Open access cultural heritage, Wikimedia Australia projects, open GLAM collections, and guidance on Indigenous cultural and intellectual property.
image: /assets/images/category/open-culture.png
issue_template: add-entry.yml
---

{% assign entries = site.data.category_data["open-culture"] %}

## GLAM

GLAM stands for Galleries, Libraries, Archives and Museums. Open GLAM is a movement for free and open access to digital cultural heritage: the collections, catalogues and digitised material that these institutions hold.

{% assign group = entries | where: "type", "glam" | sort_natural: "sort_key" %}
{% for entry in group %}
  {% include directory-entry.html entry=entry %}
{% endfor %}

## Indigenous cultural knowledge and data

Openness is not automatically appropriate for every cultural work or body of knowledge. Some knowledge carries obligations about who can hold it, share it, or speak for it.

Indigenous Data Sovereignty and Indigenous Cultural and Intellectual Property are about who decides how information about Aboriginal and Torres Strait Islander people, communities and knowledge is collected and used. [Maiam nayri Wingara](https://www.maiamnayriwingara.org/) sets out principles for Indigenous data sovereignty in Australia. The [Global Indigenous Data Alliance](https://www.gida-global.org/) publishes the [CARE principles](/glossary#care-principles), which sit alongside [FAIR](/glossary#fair-principles) in open data.

## Wikimedia

Wikimedia projects are collaborative knowledge resources, including Wikipedia, Wikidata and Wikimedia Commons. In Australia, [Wikimedia Australia](/organisations#wikimedia-australia) supports people and organisations to contribute through events, training and partnerships. You can also find the community at [WikiCon Australia](/events#wikicon-australia).

Licences and reuse conditions vary by project and item.