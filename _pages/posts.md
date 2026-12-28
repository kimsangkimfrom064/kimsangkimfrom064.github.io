---
title: "Posts"
permalink: /posts/
layout: archive
author_profile: true
---

{% assign entries_layout = 'list' %}
<div class="entries-{{ entries_layout }}">
  {% include documents-collection.html locale=page.locale entries=site.posts type=entries_layout %}
</div>
