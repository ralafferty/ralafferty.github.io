---
layout: page
permalink: /blogs/
weight: 4
seo_description: Critiques of the literature and science fiction of R.A. Lafferty, with topics including mythology, ancient history, technology, philosophy, magic and mystery.
---


<a href="https://manybooks.net/authors/laffertyr.html">
  <img hspace="30" align="right" title="Project Gutenberg ebooks" src="{{ site.baseurl }}/images/readers.jpg" height="110">
</a>

### Blog Posts

English-language discussion about the literature of R.&nbsp;A.&nbsp;Lafferty. 
<br>
<br>

{%- assign decade_csv = "" -%}
{%- for blog in site.data.blog.entries -%}
  {%- assign decade = blog.date | slice: 0, 3 | append: "0s" -%}
  {%- assign decade_list = decade_csv | split: "," -%}
  {%- unless decade_list contains decade -%}
    {%- if decade_csv == "" -%}{%- assign decade_csv = decade -%}{%- else -%}{%- assign decade_csv = decade_csv | append: "," | append: decade -%}{%- endif -%}
  {%- endunless -%}
{%- endfor -%}
{%- assign decades = decade_csv | split: "," | sort | reverse %}

<p class="blog-decade-nav">
{%- for decade in decades %}{% assign decade_count = 0 %}{% assign decade_prefix = decade | slice: 0, 3 %}{% for blog in site.data.blog.entries %}{% assign blog_prefix = blog.date | slice: 0, 3 %}{% if blog_prefix == decade_prefix %}{% assign decade_count = decade_count | plus: 1 %}{% endif %}{% endfor %}{% unless forloop.first %} &middot; {% endunless %}<a href="#{{ decade }}">{{ decade }} ({{ decade_count }})</a>{% endfor -%}
</p>
{%- for decade in decades %}
{%- assign decade_count = 0 -%}
{%- assign decade_prefix = decade | slice: 0, 3 -%}
{%- for blog in site.data.blog.entries -%}
  {%- assign blog_prefix = blog.date | slice: 0, 3 -%}
  {%- if blog_prefix == decade_prefix -%}{% assign decade_count = decade_count | plus: 1 %}{%- endif -%}
{%- endfor %}
<details class="blog-decade" id="{{ decade }}"{% if forloop.first %} open{% endif %}>
<summary style="cursor: pointer;"><strong>{{ decade }}</strong> <span style="color:gray;">({{ decade_count }} {% if decade_count == 1 %}post{% else %}posts{% endif %})</span></summary>
<table cellpadding="5">
{%- for blog in site.data.blog.entries -%}
  {%- assign blog_prefix = blog.date | slice: 0, 3 -%}
  {%- if blog_prefix == decade_prefix %}
  <tr>
    <td valign="top"><img hspace="5" vspace="5" src="{{ blog.image }}" width="40"></td>
    <td><a href="{{ blog.link }}">{{ blog.title | truncate: 70, '...' }}</a><br><em>{{ blog.author }}</em></td>
    <td valign="top" width="120" style="color:gray;">{{ blog.date }}</td>
  </tr>
  {%- endif -%}
{%- endfor %}
</table>
</details>
{%- endfor %}

<script>
(function () {
  function openHashTarget() {
    var target = document.getElementById(decodeURIComponent(location.hash.slice(1)));
    if (target && target.tagName === "DETAILS") { target.open = true; }
  }
  window.addEventListener("hashchange", openHashTarget);
  document.addEventListener("click", function (event) {
    var link = event.target.closest ? event.target.closest(".blog-decade-nav a") : null;
    if (link) { var target = document.getElementById(link.hash.slice(1)); if (target) { target.open = true; } }
  });
  openHashTarget();
})();
</script>
