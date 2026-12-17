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
  // Show {{ show }} random images. Images shown on the previous visit are skipped,
  // as long as enough others remain; the rest are never downloaded.
  (function () {
    var list = document.querySelector(".gallery");
    var items = Array.prototype.slice.call(list.children);
    var key = "gallery-last-shown", last = [];
    try { last = JSON.parse(localStorage.getItem(key)) || []; } catch (e) {}

    function src(item) { return item.querySelector("img").getAttribute("src"); }
    function shuffle(a) {   // Fisher-Yates
      for (var i = a.length - 1; i > 0; i--) {
        var j = Math.floor(Math.random() * (i + 1));
        var swap = a[i]; a[i] = a[j]; a[j] = swap;
      }
      return a;
    }
    var fresh = shuffle(items.filter(function (item) { return last.indexOf(src(item)) < 0; }));
    var recent = shuffle(items.filter(function (item) { return last.indexOf(src(item)) >= 0; }));
    var chosen = fresh.concat(recent).slice(0, {{ show }});   // recent ones only if too few others

    chosen.forEach(function (item) {
      item.hidden = false;
      item.querySelector("img").loading = "eager";
      list.appendChild(item);
    });
    try { localStorage.setItem(key, JSON.stringify(chosen.map(src))); } catch (e) {}
  })();
</script>
