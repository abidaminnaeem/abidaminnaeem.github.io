---
layout: about
title: About
permalink: /
subtitle: ""

profile:
  align: right
  image: abidaminnaeem.webp
  image_circular: false # crops the image to make it circular
  more_info: ""

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 6 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I am a Ph.D. candidate at the [University of Tennessee, Knoxville](https://www.utk.edu/), working under the supervision of [Dr. Omer San](https://tickle.utk.edu/mae/faculty/omer-san/) in the [Digital Twin Lab](https://sanlab.org/). My research lies at the intersection of applied mathematics, computational science, and scientific machine learning, with a focus on reliable and scalable predictive modeling of complex physical systems.

Currently, I am a **Graduate Research Intern** at [Oak Ridge National Laboratory (ORNL)](https://www.ornl.gov/) in the Analytics and AI Methods at Scale group, working with [Dr. Aditya Kashi](https://www.ornl.gov/staff/aditya-kashi/).

Before UTK, I earned an M.S. in Computational Science, Engineering & Mathematics at [North Carolina State University](https://www.ncsu.edu/), an M.S. in Mathematics at COMSATS University Islamabad, and a B.S. in Mathematics at Bahauddin Zakariya University. Along the way I have been a research intern at ICERM, SAMSI, and the University of Pau and Pays de l'Adour (France), and I have taught numerical analysis, linear algebra, fluid mechanics, and partial differential equations.

#### Research Interests

- **Scientific Machine Learning:** Data-driven and physics-informed learning methods, neural operators, and predictive models for complex systems governed by partial differential equations.
- **Predictive Digital Twins:** Hybrid physics- and data-driven frameworks for reliable prediction, monitoring, and modeling of complex physical and engineering systems.
- **Data Assimilation and Uncertainty Quantification:** Bayesian inversion, parameter estimation, state estimation, and uncertainty-aware prediction through the integration of observational data and computational models.
- **Computational Fluid Dynamics and Continuum Physics:** Numerical and machine learning methods for modeling turbulent flows, multiphase dynamics, and complex physical systems governed by continuum mechanics.
- **High-Performance Scientific Computing:** Scalable scientific machine learning methods for large-scale simulations, efficient computational modeling, and predictive science on high-performance computing platforms.
- **Quantum Scientific Machine Learning:** Quantum and hybrid classical–quantum learning architectures for operator learning, scientific computing, and the solution of partial differential equations.


<style>
/* Capitalize the theme-generated home page section headings. */
h2:has(> a[href$="/news/"]), h2:has(> a[href$="/publications/"]) { text-transform: capitalize; }
</style>
<script>
document.addEventListener("DOMContentLoaded", function () {
  document.querySelectorAll("h2, h3").forEach(function (heading) {
    const labels = {"news": "News", "selected publications": "Selected Publications"};
    const label = labels[heading.textContent.trim().toLowerCase()];
    if (label) { (heading.querySelector("a") || heading).textContent = label; }
  });
});
</script>
