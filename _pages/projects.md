---
layout: default
title: <Nathan Sheng> - Portfolio
permalink: /projects/
---

{% assign top_level_projects = site.projects | where_exp: "project", "project.parent_project == nil" %}
{% include project-gallery.html projects=top_level_projects %}
