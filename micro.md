---
layout: page
title: Micro
permalink: /micro
---

<p class="message">
<em>Short posts, links, thoughts, and notes that don't need a full article.</em>
</p>

{% assign micro_posts = site.micro | sort: 'date' | reverse %}
{% assign micro_by_month = micro_posts | group_by_exp: "post", "post.date | date: '%B %Y'" %}

<nav class="micro-month-nav">
{% for group in micro_by_month %}
  {% assign month_id = group.items.first.date | date: '%Y-%m' %}
  {% assign month_label = group.items.first.date | date: '%b-%Y' | upcase %}
  <a href="#month-{{ month_id }}">{{ month_label }}</a>{% unless forloop.last %} &nbsp;&middot;&nbsp; {% endunless %}
{% endfor %}
</nav>

<div class="posts">
{% for group in micro_by_month %}
  {% assign month_id = group.items.first.date | date: '%Y-%m' %}
  <h2 class="micro-month-heading" id="month-{{ month_id }}">{{ group.name }}</h2>
  {% for post in group.items %}
  <article class="post micro-post">
    <div class="micro-post-meta">
      <time datetime="{{ post.date | date_to_xmlschema }}" class="post-date">{{ post.date | date_to_string: "ordinal", "US" }}</time>
      <a class="micro-permalink" href="{{ site.baseurl }}{{ post.url }}" target="_blank" rel="noopener" title="Open this post in a new tab">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path><polyline points="15 3 21 3 21 9"></polyline><line x1="10" y1="14" x2="21" y2="3"></line></svg>
      </a>
    </div>

    {{ post.content }}
  </article>
  {% endfor %}
{% endfor %}
</div>
