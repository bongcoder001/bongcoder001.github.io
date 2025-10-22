---
layout: default
title: Home
---

# Papers & Concepts

Use the filter to search by title, tags, or venue.

<input id="q" class="filter" placeholder="Filter by title, tags, venue…" oninput="filterCards()"/>

## Latest Papers
<div id="papers">
{% assign items = site.papers | sort: 'date' | reverse %}
{% for p in items %}
  {% include card.html item=p %}
{% endfor %}
</div>

## Latest Concepts
<div id="concepts">
{% assign items = site.concepts | sort: 'date' | reverse %}
{% for c in items %}
  {% include card.html item=c %}
{% endfor %}
</div>

<script>
function filterCards(){const q=(document.getElementById('q').value||'').toLowerCase();
for(const el of document.querySelectorAll('.card')){const hay=el.getAttribute('data-haystack')||'';el.style.display=hay.includes(q)?'':'none';}}
</script>
