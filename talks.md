---
title: Talks & Service
permalink: /talks/
description: Upcoming travel, conference talks, service, and mentoring by Shikhar Shah.
---

## Upcoming Travel

{% include rows.html items=site.data.travel %}

## Conference Talks

<dl class="rows">
  {% for talk in site.data.talks %}
  <div>
    <dt>{{ talk.date | escape }}</dt>
    <dd>
      <strong>{{ talk.title | escape }}</strong>
      <span class="sub">{{ talk.venue | escape }}</span>
      {% if talk.coauthor %}<span class="sub">with {{ talk.coauthor | escape }}</span>{% endif %}
    </dd>
  </div>
  {% endfor %}
</dl>

## Service and Mentoring

{% include rows.html items=site.data.service %}
