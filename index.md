---
title: Home
description: "Huynh Le Hai Duong — AI, computer vision, UAV navigation, and reliable autonomous systems."
permalink: /
---
<section class="profile" aria-labelledby="profile-name">
  <div class="profile-sidebar">
    <img class="avatar" src="{{ site.author.avatar | relative_url }}" alt="{{ site.author.avatar_alt | escape }}" width="192" height="192" fetchpriority="high">
    <div class="academic-links" aria-label="Academic profiles">
      {% for link in site.social %}
      {% if link.url != empty and link.available != false %}
      <a href="{{ link.url | relative_url }}">[{{ link.label | escape }}]</a>
      {% else %}
      <span class="placeholder" title="[TODO: add {{ link.label | escape }}]">[TODO: {{ link.label | escape }}]</span>
      {% endif %}
      {% endfor %}
    </div>
  </div>
  <div class="profile-description">
    <p class="eyebrow">Artificial intelligence &amp; autonomous systems</p>
    <h1 id="profile-name">{{ site.author.name | escape }}</h1>
    <p class="role">{{ site.author.role | escape }}</p>
    <p class="affiliation">{{ site.author.department | escape }}<br>{{ site.author.affiliation | escape }}</p>
    <p class="email"><span class="metadata">Email:</span> {{ site.author.email_display | escape }}</p>
    <p>I study how autonomous systems can understand their surroundings and navigate reliably, with a focus on computer vision and UAV visual localization.</p>
  </div>
</section>

## About Me

I am an AI researcher with a BSc in Computer Science from the University of Science, VNU-HCM. My work connects computer vision, robotics, and reliable autonomous systems. My undergraduate thesis explored cross-view geo-localization for UAV navigation in GNSS-denied environments. I am particularly interested in understanding when a localization system can be trusted, and how uncertainty and integrity monitoring can support safer navigation.

## Research Interests

- Computer vision and visual representation learning
- UAV navigation and cross-view visual localization
- Navigation integrity monitoring and uncertainty estimation
- Embodied AI and robotics

## News

<ul class="news-list">
  <li><time datetime="2026-11">[Nov 2026]</time><span>Completed my <strong>BSc in Computer Science</strong> at the University of Science, VNU-HCM.</span></li>
  <li><span class="metadata">[TODO: MMM YYYY]</span><span>Add a verified <strong>paper acceptance, research release, or academic milestone</strong>.</span></li>
</ul>

<div class="section-heading">
  <h2 id="selected-publications">Selected Publications</h2>
  <a href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
</div>
{% assign selected_publications = site.data.publications | where: 'selected', true | sort: 'year' | reverse %}
{% for publication in selected_publications %}
{% include publication.html publication=publication %}
{% else %}
<p class="metadata">Selected publications will appear here.</p>
{% endfor %}
