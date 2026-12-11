---
layout: page
title: Curriculum vitae
permalink: /cv/
---
<p class="no-print links"><a href="javascript:window.print()">Print or save as PDF</a> <a href="https://www.linkedin.com/in/{{ site.linkedin }}/">LinkedIn</a></p>

{% for section in site.data.cv %}
<h2>{{ section.section }}</h2>
<dl class="timeline">{% for e in section.entries %}
<div><dt>{{ e.when }}</dt><dd>{{ e.what | markdownify }}</dd></div>{% endfor %}
</dl>
{% endfor %}

## Talks

<dl class="timeline">{% for t in site.data.talks %}
<div><dt>{{ t.when }}</dt><dd><p><strong>{{ t.title }}</strong><br>{{ t.where }}{% if t.note %}. {{ t.note }}{% endif %}</p></dd></div>{% endfor %}
</dl>
