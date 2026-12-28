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

You can walk into a gallery and look at a painting. Open culture asks the next question: can you download a high-resolution photograph of it, print it on a shirt, or cut it up and make something else? Usually the answer is no due to the copyright and licence attached to it.

Open culture is about making collections available and free to use. Someone has digitised the material and put it online, and the copyright has expired or a licence says what you can do with it.

Licences in open culture run along a spectrum. Some collections release everything under the most permissive terms. Others allow sharing without changes, or sharing but no commercial use. Plenty of material is free to look at and still locked down for reuse, and a lot has never been digitised at all.

Openness is not automatically appropriate for every cultural work or body of knowledge because some knowledge carries obligations about who can hold it, share it, or speak for it. 
he [Australian Institute of Aboriginal and Torres Strait Islander Studies](https://aiatsis.gov.au/) holds more than a million items you can search but not copy, and publishing any of it needs community permission. [Maiam nayri Wingara](https://www.maiamnayriwingara.org/) is an organisation that defines and advocates for Indigenous data sovereignty in Australia.

## GLAM

GLAM stands for Galleries, Libraries, Archives and Museums. Open GLAM is a movement for free and open access to digital cultural heritage: the collections, catalogues and digitised material that these institutions hold.

{% assign group = entries | where: "type", "glam" | sort_natural: "sort_key" %}
{% for entry in group %}
  {% include directory-entry.html entry=entry %}
{% endfor %}

## Languages

{% assign group = entries | where: "type", "languages" | sort_natural: "sort_key" %}
{% for entry in group %}
  {% include directory-entry.html entry=entry %}
{% endfor %}

## Wikimedia

Wikimedia projects are collaborative knowledge resources, including Wikipedia, Wikidata and Wikimedia Commons. In Australia, [Wikimedia Australia](/organisations#wikimedia-australia) supports people and organisations to contribute through events, training and partnerships. You can also find the community at [WikiCon Australia](/events#wikicon-australia).

Licences and reuse conditions vary by project and item.