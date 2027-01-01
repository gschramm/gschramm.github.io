---
layout: page
title: Projects
permalink: /projects/
description: Funded research projects and open-source software of the lab
nav: true
nav_order: 2
display_categories: [Funded projects, Open-source software]
---

<!-- cards are generated from the files in _projects/, grouped by their `category` and sorted by `importance` -->
<div class="projects">
  {% for category in page.display_categories %}
    <h2 class="category">{{ category }}</h2>
    {% assign categorized_projects = site.projects | where: "category", category %}
    {% assign sorted_projects = categorized_projects | sort: "importance" %}
    <div class="row row-cols-1 row-cols-md-3">
      {% for project in sorted_projects %}
        {% include projects.liquid %}
      {% endfor %}
    </div>
  {% endfor %}
</div>

<style>
  .post article .projects .card-title {
    font-size: 1.15rem;
    font-weight: 500;
  }
  .projects .card-text {
    font-size: 0.95rem;
  }
</style>
