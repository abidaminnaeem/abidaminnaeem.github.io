---
layout: page
permalink: /publications/
title: Publications
description: ""
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<!-- Entries come from _bibliography/papers.bib. The `pubtype` field decides the section. -->

<p class="desc" style="font-size: 0.9rem; margin-top: -0.5rem; margin-bottom: 2rem;">Preprints, journal articles, book chapters, and conference contributions, newest first. I publish as M. Abid. See also my <a style="color: var(--global-theme-color);" href="https://scholar.google.com/citations?user=Tj9QLmoAAAAJ">Google Scholar</a> profile.</p>

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Preprints</h2>
{% bibliography --group_by none --query @*[pubtype=preprint]* %}

<h2 class="bibliography">Journal articles</h2>
{% bibliography --group_by none --query @*[pubtype=journal]* %}

<div id="chapter-conference-publications">
<h2 class="bibliography">Book chapters</h2>
{% bibliography --group_by none --query @*[pubtype=chapter]* %}

<h2 class="bibliography">Conference papers &amp; abstracts</h2>
{% bibliography --group_by none --query @*[pubtype=conference]* %}

</div>

</div>
<script>
document.addEventListener('DOMContentLoaded', function () {
  document.querySelectorAll('#chapter-conference-publications .periodical').forEach(function (venue) {
    var walker = document.createTreeWalker(venue, NodeFilter.SHOW_TEXT);
    var node;
    while ((node = walker.nextNode())) {
      if (!node.nodeValue.trim()) continue;
      node.nodeValue = node.nodeValue.replace(/^(\s*)In\s+/, '$1');
      break;
    }
  });
});
</script>
