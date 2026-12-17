---
title: Teaching
permalink: /teaching/
description: Courses taught by Shikhar Shah at Emory University and elsewhere.
---

{% for group in site.data.teaching %}
<h2>{{ group.school | escape }}</h2>
<dl class="rows">
  {% for item in group.courses %}
  <div>
    <dt>{{ item.term | escape }}</dt>
    <dd>
      <strong>{{ item.course | escape }}</strong>
      <span class="sub">{{ item.role | escape }}</span>
      {% if item.description %}<span class="note">{{ item.description | escape }}</span>{% endif %}
      {% for link in item.links %}<a class="resource" href="{% if link.file %}{{ link.file | prepend: '/assets/notes/' | relative_url }}{% else %}{{ link.url }}{% endif %}"{% if link.note %} title="{{ link.note | escape }}"{% endif %}>{{ link.name | escape }}</a>{% endfor %}
    </dd>
  </div>
  {% endfor %}
</dl>
{% endfor %}
