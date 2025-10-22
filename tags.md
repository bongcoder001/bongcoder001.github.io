---
layout: default
title: Tags
permalink: /tags
---

# Tags
{% assign all = site.papers | concat: site.concepts | concat: site.notebooks %}
{% assign tags = "" | split: "" %}
{% for i in all %}
  {% for t in i.tags %}{% assign tags = tags | push: t %}{% endfor %}
{% endfor %}
{% assign uniq = tags | uniq | sort %}
<ul>
{% for t in uniq %}
  <li><strong>{{ t }}</strong>
    <ul>
    {% for i in all %}
      {% if i.tags contains t %}
        <li><a href="{{ i.url | relative_url }}">{{ i.title }}</a></li>
      {% endif %}
    {% endfor %}
    </ul>
  </li>
{% endfor %}
</ul>
