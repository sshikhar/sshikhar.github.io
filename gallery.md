---
title: Gallery
permalink: /gallery/
description: A rotating selection of images from Shikhar Shah.
---
{% comment %} Every image in assets/img/gallery/ is listed; a random `show` of them appear on each visit. {% endcomment %}
{%- assign show = 4 -%}
<ul class="gallery">
{%- assign files = site.static_files | sort: "path" -%}
{%- for file in files -%}
{%- assign ext = file.extname | downcase -%}
{%- if file.path contains "/assets/img/gallery/" -%}
{%- case ext -%}
{%- when ".jpg", ".jpeg", ".png", ".webp", ".avif", ".gif", ".svg" %}
<li hidden><a href="{{ file.path | relative_url }}" title="Open full size"><img src="{{ file.path | relative_url }}" alt="{{ file.basename | replace: '-', ' ' | replace: '_', ' ' | escape }}" width="400" height="400" loading="lazy" decoding="async"></a></li>
{%- endcase -%}
{%- endif -%}
{%- endfor %}
</ul>
<noscript><style>.gallery li:nth-child(-n+{{ show }}) { display: block; }</style></noscript>
<script>
  // Shuffle the list (Fisher-Yates) and reveal the first {{ show }}; the rest are never downloaded.
  (function () {
    var list = document.querySelector(".gallery");
    var items = Array.prototype.slice.call(list.children);
    for (var i = items.length - 1; i > 0; i--) {
      var j = Math.floor(Math.random() * (i + 1));
      var swap = items[i]; items[i] = items[j]; items[j] = swap;
    }
    items.slice(0, {{ show }}).forEach(function (item) {
      item.hidden = false;
      item.querySelector("img").loading = "eager";
      list.appendChild(item);
    });
  })();
</script>
