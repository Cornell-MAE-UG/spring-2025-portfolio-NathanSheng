---
layout: project
title: MAE Course Projects
order: 9
permalink: /projects/mae-course-projects/
image: /assets/images/ramp.jpg
show_project_image: false
---

{% assign course_projects = site.projects | where: "parent_project", page.url %}
{% include project-gallery.html projects=course_projects %}
