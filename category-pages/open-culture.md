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

## Wikimedia

Wikimedia projects are collaborative knowledge resources, including Wikipedia, Wikidata and Wikimedia Commons. In Australia, [Wikimedia Australia](/organisations#wikimedia-australia) supports people and organisations to contribute through events, training and partnerships. You can also find the community at [WikiCon Australia](/events#wikicon-australia), and explore [Wikimedia Australia's partner projects](https://wikimedia.org.au/wiki/Partner_Projects_2026-2027).

Licences and reuse conditions vary by project and item.

## Indigenous cultural knowledge and data

Openness is not automatically appropriate for every cultural work or body of knowledge. Aboriginal and Torres Strait Islander peoples have the right to govern how data about their communities, lands and knowledge is collected and used. [Indigenous Data Sovereignty](/glossary#indigenous-data-sovereignty) and Indigenous Cultural and Intellectual Property are related, but distinct; neither should be treated as permission to publish material without the appropriate authority, consent and community protocols.

These resources offer guidance on Indigenous-led governance, including the [CARE principles](/glossary#care-principles):

- [Maiam nayri Wingara](https://www.maiamnayriwingara.org/)
- [Global Indigenous Data Alliance](https://www.gida-global.org/)
- [NIAA Framework for Governance of Indigenous Data](https://www.niaa.gov.au/sites/default/files/documents/2024-05/framework-governance-indigenous-data.pdf)

## GLAM

GLAM stands for Galleries, Libraries, Archives and Museums. Open GLAM is a movement for free and open access to digital cultural heritage: the collections, catalogues and digitised material that these institutions hold.

{% assign group = entries | where: "type", "glam" | sort_natural: "sort_key" %}
{% for entry in group %}
  {% include directory-entry.html entry=entry %}
{% endfor %}