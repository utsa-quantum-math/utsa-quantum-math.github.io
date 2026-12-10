---
layout: default
title: Resources
permalink: /resources/
---
{%- comment -%}
  Generated from the _resources collection, grouped by `category`. Do not
  hand-write entries here.
{%- endcomment -%}
<div class="wrap">
  <h1>Resources</h1>
  <p class="lede">Seminar and course notes, preprints, and other material shared by the group.</p>

  {%- if site.resources.size > 0 -%}
  {%- comment -%}
    Sections listed in `order` come first, in that order; any other
    category follows, alphabetically. Within a section, resources are
    sorted alphabetically by author: each resource's `author_sort` gives the
    authors' last names in order, two spaces, then the title (single-author
    works come before joint works of the same first author).
    Preprints always follow that order. In the other sections, resources
    with a status appear first.
  {%- endcomment -%}
  {%- assign order = "Preprints|Student research|Student seminar notes|Course notes" | split: "|" -%}
  {%- assign groups = site.resources | group_by: "category" | sort: "name" -%}
  {%- for cat in order -%}
  {%- assign g = groups | where: "name", cat | first -%}
  {%- if g %}
  <h2 class="section"{% if g.name == "Course notes" %} id="course-lecture-notes"{% endif %}>{% if g.name == "Course notes" %}Course lecture notes{% else %}{{ g.name }}{% endif %}</h2>
  <ul class="talk-list">
    {%- assign sorted = g.items | sort: "author_sort", "last" -%}
    {%- if cat == "Preprints" -%}
      {%- assign items = sorted -%}
    {%- else -%}
      {%- assign with_status = sorted | where_exp: "r", "r.status" -%}
      {%- assign without_status = sorted | where_exp: "r", "r.status == nil" -%}
      {%- assign items = with_status | concat: without_status -%}
    {%- endif -%}
    {%- for r in items %}{% include resource-row.html resource=r %}{% endfor -%}
  </ul>
  {%- endif -%}
  {%- endfor -%}
  {%- for g in groups -%}
  {%- unless order contains g.name %}
  <h2 class="section">{{ g.name | default: "Other" }}</h2>
  <ul class="talk-list">
    {%- assign sorted = g.items | sort: "author_sort", "last" -%}
    {%- assign with_status = sorted | where_exp: "r", "r.status" -%}
    {%- assign without_status = sorted | where_exp: "r", "r.status == nil" -%}
    {%- assign items = with_status | concat: without_status -%}
    {%- for r in items %}{% include resource-row.html resource=r %}{% endfor -%}
  </ul>
  {%- endunless -%}
  {%- endfor -%}
  {%- else %}
  <p class="empty">Nothing here yet.</p>
  {%- endif %}
</div>
