---
layout: default
title: Notebooks
permalink: /notebooks/
---
# Notebooks
<p>Drop <code>.ipynb</code> files into <code>notebooks/</code>. The GitHub Action will render them to HTML in <code>assets/notebooks/</code>. Create an entry below to link the rendered notebook.</p>

{% assign items = site.notebooks | sort: 'date' | reverse %}
<input id="q" class="filter" placeholder="Filter…" oninput="filterCards()"/>
<div id="list">
{% for n in items %}
  {% include card.html item=n %}
{% endfor %}
</div>
<script>
function filterCards(){const q=(document.getElementById('q').value||'').toLowerCase();
for(const el of document.querySelectorAll('.card')){const hay=el.getAttribute('data-haystack')||'';el.style.display=hay.includes(q)?'':'none';}}
</script>
