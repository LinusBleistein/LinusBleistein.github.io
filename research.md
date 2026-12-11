---
layout: page
title: Research
permalink: /research/
---
I am generally interested in problems at the intersection of healthcare, learning theory and trustworthy ML. I have recently started working on sequential decision making, large language models and foundation models.

Stars denote equal contribution. Open **Summary** under a paper for a one-paragraph overview.
{: .meta}

## Publications

<ul class="pubs">{% for pub in site.data.publications %}{% if pub.type == "publication" %}{% include publication.html pub=pub %}{% endif %}{% endfor %}</ul>

## Preprints

<ul class="pubs">{% for pub in site.data.publications %}{% if pub.type == "preprint" %}{% include publication.html pub=pub %}{% endif %}{% endfor %}</ul>
