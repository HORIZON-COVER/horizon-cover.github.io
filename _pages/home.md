---
title: "Home"
layout: home
sitemap: false
permalink: index.html
excerpt: "COVER: cooperative, connected and intelligent drones (UAVs) for emergency response. Horizon Europe Marie Skłodowska-Curie Staff Exchanges project, grant 101086228, coordinated by TU/e."
---
<center>
<img src="/assets/images/funded-by-eu.svg" width="50%" alt="Funded by the European Union"/>
</center>

<p style="text-align:center; font-size:0.85em;">COVER has received funding from the European Union's Horizon Europe research and innovation programme under the Marie Skłodowska-Curie grant agreement No 101086228.</p>



Unmanned Aerial Vehicles (UAVs) are the promising technologies for the emergency response applications (ERAs) to provide more efficient and faster services to save lives and reduce economic loss. This project aims to develop an innovative cooperative, connected and intelligent UAVs (CIUs) for ERAs, where sensing and computing resources, and flying information from individual UAV could be shared and exploited through effective communications and control of the CIUs.



<div class="home-news">
<h2>Latest news</h2>
<ul>
{% for post in site.posts limit:5 %}
  <li><span class="home-news__date">{{ post.date | date: "%-d %B %Y" }}</span> <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
<p><a href="/news/">All news &rarr;</a> · <a href="/events/">Exchanges, summer schools and conferences &rarr;</a></p>
</div>

<style>
.home-news{ margin: 1.5em 0 2em; }
.home-news ul{ list-style: none; padding-left: 0; }
.home-news li{ margin-bottom: 0.4em; }
.home-news__date{ display: inline-block; min-width: 9.5em; color: #7a8288; font-size: 0.85em; }
</style>

<center>
<img src=" /../assets/images/drone.png" width="100%"/>
</center>
