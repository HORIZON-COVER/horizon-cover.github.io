---
title: "Events & News"
permalink: /news/
layout: archive
author_profile: false
excerpt: "Events, news and videos of the COVER project on cooperative and intelligent UAVs for emergency response."
---

<style>
.video-grid{
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5em;
    margin-bottom: 1.5em;
}
.video-grid figure{ margin: 0; display: block; }  /* theme makes figure a flex box, which collapses the video frame to 0 width */
.video-frame{
    width: 100%;
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
}
.video-frame iframe{
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    border: 0;
}
.video-grid figcaption, figure figcaption{ font-size: 0.8em; }
.news-list ul{ list-style: none; padding-left: 0; }
.news-list li{ margin-bottom: 0.4em; }
.news-date{ display: inline-block; min-width: 7em; color: #7a8288; font-size: 0.85em; }
</style>

COVER shares its results with researchers, industry and the public: through papers and conference talks, workshops and a summer school, industry events, public outreach and videos. Our papers are listed on the [Publications](/publications/) page and our published reports on the [Deliverables](/deliverables/) page.

## News

{% assign postsByYear = site.posts | where_exp: "item", "item.hidden != true" | group_by_exp: 'post', 'post.date | date: "%Y"' %}
<div class="news-list">
{% for year in postsByYear %}
<h3>{{ year.name }}</h3>
<ul>
{% for post in year.items %}
  <li><span class="news-date">{{ post.date | date: "%-d %B" }}</span> <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
{% endfor %}
</div>

## Highlights

### Videos

Simulations and experiments from WP4, *Intelligent Cooperative UAV Control for Emergency Response Applications* (TU/e), made by Shuhao Qi.

<div class="video-grid">
  <figure>
    <div class="video-frame">
      <iframe src="https://www.youtube-nocookie.com/embed/r1aecBOeDq0" title="Automated Formation Control Synthesis from Temporal Logic Specifications" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
    <figcaption><b>Formation control from a mission in temporal logic.</b> A UAV swarm follows an obstacle-free path and adapts its formation to satisfy its mission. S. Qi, Z. Zhang, S. Haesaert, Z. Sun, IEEE CDC 2023 (report D4.1).</figcaption>
  </figure>
  <figure>
    <div class="video-frame">
      <iframe src="https://www.youtube-nocookie.com/embed/-0KMY1w0X18" title="VernaCopter: Disambiguated Natural-Language-Driven Robot via Formal Specifications" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
    <figcaption><b>VernaCopter: instructing a drone in natural language.</b> A large language model turns instructions into a formal specification. T. van de Laar, Z. Zhang, S. Qi, S. Haesaert, Z. Sun, <a href="https://arxiv.org/abs/2409.09536">arXiv:2409.09536</a> (report D4.1).</figcaption>
  </figure>
  <figure>
    <div class="video-frame">
      <iframe src="https://www.youtube-nocookie.com/embed/r8v7qULA3fM" title="Avoiding Deadlocks Is Not Enough: Analysis and Resolution of Blocked Airplanes" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
    <figcaption><b>Avoiding deadlocks is not enough.</b> When safe aircraft block each other, and how to resolve it. S. Qi, Z. Zhang, Z. Sun, S. Haesaert, <a href="https://arxiv.org/abs/2411.16911">arXiv:2411.16911</a> (report D4.2).</figcaption>
  </figure>
  <figure>
    <div class="video-frame">
      <iframe src="https://www.youtube-nocookie.com/embed/7TjrVCJQswM" title="Integrating Opinion Dynamics into Safety Control for Decentralized Airplane Encounter Resolution" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
    <figcaption><b>Opinion dynamics for safe encounters.</b> Two aircraft agree on which side to pass, without communicating. S. Qi, Z. Tang, Z. Sun, S. Haesaert, IEEE/RSJ IROS 2025 (report D4.2).</figcaption>
  </figure>
</div>

### Workshops and summer school

**Workshop at the European Control Conference, 25 June 2024, KTH Stockholm.** *Advanced sensory-based estimation and control of autonomous vehicles: from theory to practice*, co-organised by Zhiyong Sun (TU/e), with 30 international attendees. [Workshop website](https://sites.google.com/view/2024ecc-workshop/home-page).

**COVER summer school I, 4–5 July 2024, TU/e, Eindhoven.** About ten invited talks, on site and online, by COVER partners and external speakers on communications, computing and control, held together with the project's mid-term meeting (report D5.2). TU/e's AI institute EAISI announced it [on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7213924690623410176/).

<figure>
  <img src="/assets/images/news/summerschool2024-group.jpg" alt="Speakers and participants of the COVER summer school">
  <figcaption>Speakers and participants of the first COVER summer school, TU/e, July 2024.</figcaption>
</figure>

### Conferences and talks

COVER results have been presented at, among others:

- IEEE Conference on Decision and Control (CDC) 2023, Singapore
- American Control Conference (ACC) 2023
- IEEE Global Communications Conference (Globecom) 2023
- IEEE/CIC International Conference on Communications in China (ICCC) 2023
- European Control Conference (ECC) 2024
- Australian & New Zealand Control Conference (ANZCC) 2024
- WINCOM 2024: keynote by Marco Di Renzo (CentraleSupélec)
- IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) 2025
- IFAC World Congress 2026

Researchers on COVER staff exchanges also gave seminars at their host organisations, for example Ming Xiao (KTH) on distributed machine learning for UAVs at Ranplan Wireless, November 2023.

### Industry

In March 2025 **Ranplan Wireless** showed COVER at IEEE WCNC 2025 in Milan, with the project flyer on its booth.

<figure>
  <img src="/assets/images/news/wcnc2025-ranplan-booth.jpg" alt="COVER flyer on the Ranplan Wireless booth at IEEE WCNC 2025">
  <figcaption>The COVER flyer (front left) on the Ranplan Wireless booth at IEEE WCNC 2025, Milan.</figcaption>
</figure>

### Public outreach

In June 2025 the University of Göttingen team brought COVER to the **Göttingen Night of Science**, which drew about 25,000 visitors, among them many children, teenagers and families. A screen showed drone demonstrations from TU/e's Autonomous Motion Control Lab: aggressive quadrotor flight, obstacle avoidance, safe stabilisation, drone swarms and autonomous landing (report D5.4).

<figure>
  <img src="/assets/images/news/nightofscience2025-screen.jpg" alt="Slide on multiple-obstacle collision avoidance by drones, shown at the Göttingen Night of Science">
  <figcaption>Drones avoiding multiple obstacles: one of the TU/e demonstrations shown at the Göttingen Night of Science, June 2025.</figcaption>
</figure>

<p style="font-size:0.8em;">COVER has received funding from the European Union's Horizon Europe research and innovation programme under the Marie Skłodowska-Curie grant agreement No 101086228. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Executive Agency (REA). Neither the European Union nor the granting authority can be held responsible for them.</p>
