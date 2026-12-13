---
layout: project
title: Autonomous Sailboat Control
order: 4
parent_project: /projects/mae-course-projects/
description: MAE 3260
image: /assets/images/sailboat-studio.png
show_project_image: false
---

{% assign studio_url = '/assets/demos/sailboat-studio.html' | relative_url %}

<h2>Sailboat Studio</h2>
<p><a href="{{ studio_url }}">Open the simulator full screen</a></p>
<iframe class="project-studio" src="{{ studio_url }}" title="Sailboat Studio simulator" sandbox="allow-scripts allow-downloads"></iframe>

<h2>Project Report</h2>

{% assign report_url = '/assets/reports/mae-3260-autonomous-sailboat-control.pdf' | relative_url %}

<p>MAE 3260 final group project report</p>
<p><a href="{{ report_url }}">Open the autonomous sailboat control report (PDF)</a></p>

<object class="project-report" data="{{ report_url }}" type="application/pdf" aria-label="MAE 3260 autonomous sailboat control project report">
  <p><a href="{{ report_url }}">Read the project report (PDF)</a></p>
</object>
