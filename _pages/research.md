---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 1
---

<style>
.research-grid {display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1.4rem;margin:1.5rem 0 2rem;}
.research-card {border:1px solid var(--global-divider-color);border-radius:10px;overflow:hidden;background:var(--global-bg-color);display:flex;flex-direction:column;}
.research-visual {height:190px;display:flex;align-items:center;justify-content:center;background:#fff;padding:12px;}
.research-visual img {width:100%;height:100%;object-fit:contain;}
.research-body {padding:1.1rem;flex:1;}
.research-body h2 {font-size:1.18rem;margin:0 0 .6rem;}
.research-body p {font-size:.95rem;line-height:1.55;}
.research-note {font-size:.78rem;color:var(--global-text-color-light);}
@media(max-width:700px){.research-grid{grid-template-columns:1fr;}}

.science-hero{position:relative;overflow:hidden;background:#071827;color:#fff;border-radius:16px;min-height:330px;display:flex;align-items:center;margin:1rem 0}.science-hero canvas{position:absolute;inset:0;width:100%;height:100%;opacity:.85}.science-hero-copy{position:relative;padding:2rem;max-width:490px;background:linear-gradient(90deg,#071827 25%,transparent);z-index:1}.science-hero-copy h2{font-size:clamp(1.8rem,4vw,2.8rem);font-weight:600;line-height:1.1;color:white}.science-hero-copy small{letter-spacing:.15em;color:#78e4df}.science-hero-copy button{border:1px solid #76b9c8;background:#102b3d;color:white;border-radius:5px;padding:.35rem .7rem;font-size:.8rem}.research-card{transition:transform .2s,box-shadow .2s}.research-card:hover{transform:translateY(-3px);box-shadow:0 8px 24px #0002}.research-art{width:100%;height:210px;display:block;background:#081a2b}.research-visual{height:auto;padding:0;display:block;background:transparent}.research-visual img{display:none}.research-visual:focus-visible{outline:3px solid #36b8cb}.research-body h2{font-weight:600}.research-note{line-height:1.5}@media(prefers-reduced-motion:reduce){.research-card{transition:none}} 

.research-visual img{display:block;width:100%;height:auto;aspect-ratio:4/3;object-fit:contain;background:#071827}.research-visual{display:block}.hero-field{position:absolute;inset:0 0 0 42%;display:block}.hero-field img{width:100%;height:100%;object-fit:cover}.science-hero-copy{pointer-events:none;background:linear-gradient(90deg,#071827 40%,transparent);max-width:60%}.hero-field:focus-visible{outline:3px solid #78e4df;outline-offset:-4px}@media(max-width:700px){.hero-field{inset:0 0 0 30%}.science-hero-copy{max-width:85%}}

.science-hero{display:grid;grid-template-columns:1fr 1fr;background:#0d1925;min-height:0;align-items:stretch;}
.science-hero-copy{max-width:none;padding:2rem;pointer-events:auto;background:none;align-self:center;}
.science-hero-copy h2{color:#fff!important;font-size:clamp(1.65rem,3vw,2.5rem);}
.science-hero-copy p{color:#e4edf4!important;margin-bottom:0;line-height:1.6;}
.hero-field{position:relative;inset:auto;display:flex;align-items:center;background:#101e2a;}
.hero-field img{display:block;width:100%;height:auto;object-fit:contain;}
.hero-field{background:#0d1925;}
.research-body{display:flex;flex-direction:column;}.research-body h2{min-height:2.8em;}.research-body .research-note{margin-top:auto;}
footer{display:none!important;}
@media(max-width:700px){.science-hero{grid-template-columns:1fr;}.science-hero-copy{padding:1.5rem;}.research-body h2{min-height:0;}}
.science-hero{display:block;min-height:0;}
.science-hero-copy{max-width:100%;padding:2rem;}
.science-hero-copy h2{margin:.5rem 0 .75rem;}
@media(max-width:700px){.science-hero-copy{padding:1.5rem;}}
.research-card[data-science="flow"] .research-visual img{object-fit:cover;object-position:center;}
</style>

<div class="science-hero"><div class="science-hero-copy"><small>COMPUTATION · PHYSICS · INTELLIGENCE</small><h2>Learning the dynamics of the physical world.</h2><p>Mathematically grounded learning methods for simulation, inference, and prediction of complex physical systems.</p></div></div>

<div class="research-grid">
<article class="research-card" data-science="operator">
  <a class="research-visual" href="{{ '/assets/img/research/visual-operator.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-operator.webp' | relative_url }}" alt="Analytical Poisson forcing and solution" loading="lazy"></a>
  <div class="research-body">
    <h2>Scientific Machine Learning</h2>
    <p>I develop neural operators and physics-informed learning methods for partial differential equations. My research focuses on learning mappings between functions, improving generalization across physical regimes and resolutions, and constructing efficient surrogate models for complex scientific and engineering systems.</p>

  </div>
</article>
<article class="research-card" data-science="twin">
  <a class="research-visual" href="{{ '/assets/img/research/visual-twin.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-twin.webp' | relative_url }}" alt="Conceptual physical-system and predictive-twin fields" loading="lazy"></a>
  <div class="research-body">
    <h2>Predictive Digital Twins</h2>
    <p>I investigate predictive digital twins that integrate physics-based numerical models, observational data, and scientific machine learning. My research focuses on efficient surrogate prediction, model updating, and reliable computational frameworks for monitoring and forecasting the behavior of complex physical systems.</p>

  </div>
</article>
<article class="research-card" data-science="uncertainty">
  <a class="research-visual" href="{{ '/assets/img/research/visual-uncertainty.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-uncertainty.webp' | relative_url }}" alt="Illustrative state estimation and uncertainty ensemble" loading="lazy"></a>
  <div class="research-body">
    <h2>Data Assimilation and Uncertainty Quantification</h2>
    <p>I develop methods for integrating observations with computational models through data assimilation, Bayesian inversion, and uncertainty quantification. My research addresses state and parameter estimation, flow-adaptive covariance modeling, and reliable inference in nonlinear and shock-dominated physical systems.</p>

  </div>
</article>
<article class="research-card" data-science="flow">
  <a class="research-visual" href="{{ '/assets/img/research/visual-flow.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-flow.webp' | relative_url }}" alt="Reference vorticity field, 2048 × 2048 (research result)" loading="lazy"></a>
  <div class="research-body">
    <h2>Computational Fluid Dynamics and Continuum Physics</h2>
    <p>I investigate numerical and machine learning methods for turbulent flows, multiphase systems, and continuum physics. My research focuses on multiscale flow reconstruction, super-resolution, and accurate representation of complex physical structures using data-driven approaches and physics-based computational models.</p>

  </div>
</article>
<article class="research-card" data-science="hpc">
  <a class="research-visual" href="{{ '/assets/img/research/visual-hpc.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-hpc.webp' | relative_url }}" alt="Illustrative 3D computational domain" loading="lazy"></a>
  <div class="research-body">
    <h2>High-Performance Scientific Computing</h2>
    <p>I investigate scalable scientific machine learning and neural operators for large-scale computational physics. My research at ORNL explores scientific foundation models, efficient computational workflows, and the integration of high-performance computing with predictive modeling for complex continuum systems.</p>

  </div>
</article>
<article class="research-card" data-science="quantum">
  <a class="research-visual" href="{{ '/assets/img/research/visual-quantum.webp' | relative_url }}"><img src="{{ '/assets/img/research/visual-quantum.webp' | relative_url }}" alt="Illustrative quantum wave amplitude and probability density" loading="lazy"></a>
  <div class="research-body">
    <h2>Quantum Scientific Machine Learning</h2>
    <p>I explore hybrid classical–quantum learning methods for scientific computing and partial differential equations. My research investigates quantum neural operators, parameterized quantum circuits, and their potential for representing complex physical mappings within mathematically grounded scientific machine learning frameworks.</p>

  </div>
</article>
</div>

