---
layout: default
title: Concepts
permalink: /concepts/
---
# Concepts
{% assign items = site.concepts | sort: 'date' | reverse %}
<input id="q" class="filter" placeholder="Filter…" oninput="filterCards()"/>
<div id="list">
{% for c in items %}
  {% include card.html item=c %}
{% endfor %}
</div>
<script>
function filterCards(){const q=(document.getElementById('q').value||'').toLowerCase();
for(const el of document.querySelectorAll('.card')){const hay=el.getAttribute('data-haystack')||'';el.style.display=hay.includes(q)?'':'none';}}
</script>
