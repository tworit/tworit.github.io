---
layout: default
title: Writing Archive | Tworit Dash
permalink: /archive/
---
<section class="archive-page shell">
  <p class="kicker">Beyond research</p>
  <h1>Stories and notes</h1>
  <p class="intro">I started this blog in 2014. You'll find my old Jekyll and Octopress posts here as well, including the story of my first trip abroad with a robot in my luggage.</p>
  <div class="archive-summary"><span><strong>{{ site.posts | size }}</strong> posts</span></div>
  <div class="archive-list">
    {% for post in site.posts %}<a href="{{ post.url | relative_url }}"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%Y' }}</time><strong>{{ post.title }}</strong><span>{{ post.archive_topic | default: 'Original blog' }} →</span></a>{% endfor %}
  </div>
  <div class="beyond-strip"><p class="kicker">Beyond research</p><p>Conference speaker · hardware tinkerer · Ruby instructor · sketcher · cyclist · lifelong learner</p></div>
</section>
