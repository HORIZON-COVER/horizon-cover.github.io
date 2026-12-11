---
title: "Shuhao Qi defends his PhD thesis"
date: 2026-12-11T08:00:00+01:00
categories:
  - news
tags:
  - people
  - WP4
---

On **9 December 2026**, Shuhao Qi successfully defended his PhD thesis at Eindhoven University of Technology (TU/e): *Trustworthy Multi-Agent Interaction: Safety, Logic and Awareness*. His promotors were Sofie Haesaert and Siep Weiland (TU/e). Zhiyong Sun, now at Peking University and originally COVER's coordinator at TU/e, was his co-promotor until he left TU/e and remained on the doctorate committee as adviser. Congratulations, Dr. Qi!

Within COVER, Shuhao worked in WP4, *Intelligent Cooperative UAV Control for Emergency Response Applications*, at TU/e. Together with Sofie Haesaert he was lead editor of the WP4 reports D4.1 and D4.2 (both available on our [Deliverables](/deliverables/) page). His COVER research asks how several drones can carry out a mission together safely and reliably, even when they cannot communicate with each other.

## Flying in formation, from a mission description

How do you tell a swarm of drones what to do, and make sure it does it? In D4.1, the mission is written as a formal specification in temporal logic, for example "reach the goal, and return home to recharge when the battery is low". From this, a controller is built that makes the swarm satisfy the specification however the environment changes, while the swarm keeps its formation and adapts it to pass through narrow spaces. This work was presented at the IEEE Conference on Decision and Control (CDC) in 2023.

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/r1aecBOeDq0" title="Automated Formation Control Synthesis from Temporal Logic Specifications" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Talking to a drone: VernaCopter

Writing temporal logic requires expert knowledge. VernaCopter, also part of D4.1, lets non-expert users instruct a drone in natural language. A large language model translates the instructions into a formal specification, which removes ambiguity before the drone acts on it.

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/-0KMY1w0X18" title="VernaCopter: Disambiguated Natural-Language-Driven Robot via Formal Specifications" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## When safe is not enough: avoiding blocked encounters

Safety controllers keep aircraft apart, but when two of them meet in a symmetric encounter they can block each other: each one stays safe, and none of them reaches its goal. D4.2 shows when this happens, and resolves it without any communication between the aircraft, which matters when the data link fails, as it often does in disaster areas. Each aircraft gets an "opinion dynamics" module, inspired by collective decision-making in animal groups, that lets the two aircraft quickly agree on which side to pass. The opinion-dynamics work was accepted at IROS 2025.

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/r8v7qULA3fM" title="Avoiding Deadlocks Is Not Enough: Analysis and Resolution of Blocked Airplanes" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden; margin-top:1em;">
  <iframe src="https://www.youtube-nocookie.com/embed/7TjrVCJQswM" title="Integrating Opinion Dynamics into Safety Control for Decentralized Airplane Encounter Resolution" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

We thank Shuhao for his contributions to COVER and wish him all the best in the next step of his career.
