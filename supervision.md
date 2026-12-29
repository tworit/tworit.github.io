---
layout: default
title: MSc theses I supervised | Tworit Dash
permalink: /supervision/
---
<h1>MSc theses I supervised</h1>
  <div class="supervision-list">{% for thesis in site.data.supervision %}<a class="supervision-item" href="{{ thesis.url }}"><span class="supervision-year">{{ thesis.year }}</span><div><p>{{ thesis.student }}</p><h3>{{ thesis.title }}</h3><span>{{ thesis.context }}</span></div><span class="supervision-arrow" aria-hidden="true">↗</span></a>{% endfor %}</div>
