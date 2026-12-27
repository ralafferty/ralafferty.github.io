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

{%- assign blogs = site.data.blog.entries -%}
{%- assign decade_csv = "" -%}
{%- for blog in blogs -%}
  {%- assign decade = blog.date | slice: 0, 3 | append: "0s" -%}
  {%- assign decade_list = decade_csv | split: "," -%}
  {%- unless decade_list contains decade -%}
    {%- if decade_csv == "" -%}{%- assign decade_csv = decade -%}{%- else -%}{%- assign decade_csv = decade_csv | append: "," | append: decade -%}{%- endif -%}
  {%- endunless -%}
{%- endfor -%}
{%- assign decades = decade_csv | split: "," | sort | reverse %}

<div class="blog-filter" id="blog-filter-box" hidden>
<label class="blog-filter-label" for="blog-filter">Filter blog posts</label>
<div class="blog-filter-row">
<input type="search" id="blog-filter" class="blog-filter-input" placeholder="Filter {{ blogs | size }} posts by title, author, year, or site&hellip;" autocomplete="off" spellcheck="false">
<button type="button" id="blog-filter-clear" class="blog-filter-clear" hidden>Clear</button>
</div>
<p class="blog-filter-status" id="blog-filter-status" role="status" aria-live="polite"></p>
</div>

<p class="blog-decade-nav">
{%- for decade in decades %}{% assign decade_count = 0 %}{% assign decade_prefix = decade | slice: 0, 3 %}{% for blog in blogs %}{% assign blog_prefix = blog.date | slice: 0, 3 %}{% if blog_prefix == decade_prefix %}{% assign decade_count = decade_count | plus: 1 %}{% endif %}{% endfor %}{% unless forloop.first %} &middot; {% endunless %}<a href="#{{ decade }}">{{ decade }} ({{ decade_count }})</a>{% endfor -%}
<span class="blog-decade-toggle-wrap" id="blog-decade-toggle-wrap" hidden> &middot; <button type="button" class="blog-decade-toggle" id="blog-decade-toggle" aria-expanded="false">Expand all</button></span>
</p>
{%- for decade in decades %}
{%- assign decade_count = 0 -%}
{%- assign decade_prefix = decade | slice: 0, 3 -%}
{%- assign year_csv = "" -%}
{%- for blog in blogs -%}
  {%- assign blog_prefix = blog.date | slice: 0, 3 -%}
  {%- if blog_prefix == decade_prefix -%}
    {%- assign decade_count = decade_count | plus: 1 -%}
    {%- assign blog_year = blog.date | slice: 0, 4 -%}
    {%- assign year_list = year_csv | split: "," -%}
    {%- unless year_list contains blog_year -%}
      {%- if year_csv == "" -%}{%- assign year_csv = blog_year -%}{%- else -%}{%- assign year_csv = year_csv | append: "," | append: blog_year -%}{%- endif -%}
    {%- endunless -%}
  {%- endif -%}
{%- endfor -%}
{%- assign years = year_csv | split: "," | sort | reverse %}
<details class="blog-decade" id="{{ decade }}"{% if forloop.first %} open{% endif %}>
<summary><span class="blog-decade-label"><strong>{{ decade }}</strong> <span class="blog-decade-count">({{ decade_count }} {% if decade_count == 1 %}post{% else %}posts{% endif %})</span></span></summary>
{%- for year in years %}
{%- assign year_count = 0 -%}
{%- for blog in blogs -%}
  {%- assign blog_year = blog.date | slice: 0, 4 -%}
  {%- if blog_year == year -%}{% assign year_count = year_count | plus: 1 %}{%- endif -%}
{%- endfor %}
<section class="blog-year-group" aria-labelledby="blogs-{{ year }}">
<h4 class="blog-year" id="blogs-{{ year }}">{{ year }} <span class="blog-year-count">({{ year_count }})</span></h4>
<ul class="blog-list">
{%- for blog in blogs -%}
  {%- assign blog_year = blog.date | slice: 0, 4 -%}
  {%- if blog_year == year -%}
    {%- assign blog_domain = "" -%}
    {%- assign blog_link = blog.link | strip -%}
    {%- if blog_link != "" -%}
      {%- assign blog_domain = blog_link | remove: "https://" | remove: "http://" | split: "/" | first | split: "?" | first | downcase -%}
      {%- assign domain_start = blog_domain | slice: 0, 4 -%}
      {%- if domain_start == "www." -%}{%- assign blog_domain = blog_domain | remove_first: "www." -%}{%- endif -%}
    {%- endif -%}
    {%- assign blog_month = blog.date | slice: 5, 2 -%}
    {%- case blog_month -%}
      {%- when "01" -%}{%- assign blog_month_name = "Jan" -%}
      {%- when "02" -%}{%- assign blog_month_name = "Feb" -%}
      {%- when "03" -%}{%- assign blog_month_name = "Mar" -%}
      {%- when "04" -%}{%- assign blog_month_name = "Apr" -%}
      {%- when "05" -%}{%- assign blog_month_name = "May" -%}
      {%- when "06" -%}{%- assign blog_month_name = "Jun" -%}
      {%- when "07" -%}{%- assign blog_month_name = "Jul" -%}
      {%- when "08" -%}{%- assign blog_month_name = "Aug" -%}
      {%- when "09" -%}{%- assign blog_month_name = "Sep" -%}
      {%- when "10" -%}{%- assign blog_month_name = "Oct" -%}
      {%- when "11" -%}{%- assign blog_month_name = "Nov" -%}
      {%- when "12" -%}{%- assign blog_month_name = "Dec" -%}
      {%- else -%}{%- assign blog_month_name = "" -%}
    {%- endcase -%}
    {%- assign blog_day = blog.date | slice: 8, 2 | plus: 0 -%}
<li class="blog-entry" data-date="{{ blog.date }}">
<img class="blog-avatar" src="{{ blog.image }}" alt="" width="40" height="40" loading="lazy">
<div class="blog-entry-main">
<a class="blog-title" href="{{ blog.link }}">{{ blog.title | strip | newline_to_br | replace: "<br />", " " | replace: "<br>", " " | strip_newlines }}</a>
<div class="blog-meta"><em>{{ blog.author }}</em>{% if blog_domain != "" %} <span class="blog-domain">&middot; {{ blog_domain }}</span>{% endif %}</div>
</div>
<time class="blog-date" datetime="{{ blog.date }}">{% if blog_month_name != "" %}{{ blog_month_name }} {{ blog_day }}, {{ blog_year }}{% else %}{{ blog.date }}{% endif %}</time>
</li>
  {%- endif -%}
{%- endfor %}
</ul>
</section>
{%- endfor %}
</details>
{%- endfor %}

<script>
(function () {
  var decades = Array.prototype.slice.call(document.querySelectorAll("details.blog-decade"));
  if (!decades.length) { return; }
  var entries = Array.prototype.slice.call(document.querySelectorAll(".blog-entry"));
  var total = entries.length;
  var filterBox = document.getElementById("blog-filter-box");
  var input = document.getElementById("blog-filter");
  var clearButton = document.getElementById("blog-filter-clear");
  var status = document.getElementById("blog-filter-status");
  var toggleWrap = document.getElementById("blog-decade-toggle-wrap");
  var toggle = document.getElementById("blog-decade-toggle");

  function normalize(text) {
    return (text || "").toLowerCase().replace(/\s+/g, " ").trim();
  }
  entries.forEach(function (entry) {
    entry.blogSearchText = normalize(entry.textContent + " " + (entry.getAttribute("data-date") || ""));
  });

  function hashTarget() {
    var id = decodeURIComponent((location.hash || "").slice(1));
    var target = id ? document.getElementById(id) : null;
    return target && target.tagName === "DETAILS" ? target : null;
  }
  function isFiltering() {
    return normalize(input.value) !== "";
  }
  function updateToggle() {
    var visible = decades.filter(function (decade) { return !decade.hidden; });
    var allOpen = visible.length > 0 && visible.every(function (decade) { return decade.open; });
    toggle.textContent = allOpen ? "Collapse all" : "Expand all";
    toggle.setAttribute("aria-expanded", allOpen ? "true" : "false");
  }
  function restoreDefault() {
    var target = hashTarget();
    decades.forEach(function (decade, index) {
      decade.hidden = false;
      decade.open = index === 0 || decade === target;
      Array.prototype.forEach.call(decade.querySelectorAll(".blog-year-group"), function (group) { group.hidden = false; });
    });
    entries.forEach(function (entry) { entry.hidden = false; });
    status.textContent = "";
    clearButton.hidden = true;
    updateToggle();
  }
  function applyFilter() {
    var query = normalize(input.value);
    if (!query) { restoreDefault(); return; }
    var terms = query.split(" ");
    var shown = 0;
    decades.forEach(function (decade) {
      var decadeShown = 0;
      Array.prototype.forEach.call(decade.querySelectorAll(".blog-year-group"), function (group) {
        var groupShown = 0;
        Array.prototype.forEach.call(group.querySelectorAll(".blog-entry"), function (entry) {
          var matches = terms.every(function (term) { return entry.blogSearchText.indexOf(term) !== -1; });
          entry.hidden = !matches;
          if (matches) { groupShown += 1; }
        });
        group.hidden = groupShown === 0;
        decadeShown += groupShown;
      });
      decade.hidden = decadeShown === 0;
      if (decadeShown > 0) { decade.open = true; }
      shown += decadeShown;
    });
    status.textContent = shown === 0
      ? "No posts match \u201c" + input.value.trim() + "\u201d (0 of " + total + " posts)"
      : "Showing " + shown + " of " + total + " posts";
    clearButton.hidden = false;
    updateToggle();
  }
  function openHashTarget() {
    var target = hashTarget();
    if (target && !target.hidden) { target.open = true; updateToggle(); }
  }

  input.addEventListener("input", applyFilter);
  input.addEventListener("search", applyFilter);
  input.addEventListener("keydown", function (event) {
    if (event.key === "Escape" && input.value) { input.value = ""; applyFilter(); }
  });
  clearButton.addEventListener("click", function () {
    input.value = "";
    applyFilter();
    input.focus();
  });
  toggle.addEventListener("click", function () {
    var expand = toggle.getAttribute("aria-expanded") !== "true";
    decades.forEach(function (decade) { if (!decade.hidden) { decade.open = expand; } });
    updateToggle();
  });
  decades.forEach(function (decade) { decade.addEventListener("toggle", updateToggle); });
  window.addEventListener("hashchange", openHashTarget);
  document.addEventListener("click", function (event) {
    var link = event.target.closest ? event.target.closest(".blog-decade-nav a") : null;
    if (!link) { return; }
    var target = document.getElementById(link.hash.slice(1));
    if (target && target.tagName === "DETAILS" && !target.hidden) { target.open = true; updateToggle(); }
  });

  filterBox.hidden = false;
  toggleWrap.hidden = false;
  if (input.value) { applyFilter(); } else { restoreDefault(); }
  openHashTarget();
})();
</script>
