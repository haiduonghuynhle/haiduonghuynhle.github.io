---
title: Publications
description: "Research publications by Huynh Le Hai Duong in computer vision, UAV localization, and reliable navigation."
permalink: /publications/
---
# Publications

Research in computer vision, visual localization, and reliable autonomous navigation. Author order follows the published work.

{% assign publication_years = site.data.publications | group_by: 'year' | sort: 'name' | reverse %}
{% for year in publication_years %}
<section class="publication-year" aria-labelledby="year-{{ year.name }}">
  <h2 id="year-{{ year.name }}">{{ year.name }}</h2>
  {% for publication in year.items %}
  {% include publication.html publication=publication %}
  {% endfor %}
</section>
{% else %}
<p class="metadata">Publications will be added here.</p>
{% endfor %}
