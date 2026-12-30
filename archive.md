---
layout: default
title: Archive
permalink: /archive/
---
<section class="page-content">
  <p class="eyebrow"><a href="{{ '/' | relative_url }}">← Back to posts</a></p>
  <h1>Archive</h1>
  {% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
  {% for year in posts_by_year %}
    <h2 class="year">{{ year.name }}</h2>
    <ul>
      {% for post in year.items %}
        <li class="post-row">
          <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d" }}</time>
        </li>
      {% endfor %}
    </ul>
  {% endfor %}
</section>
