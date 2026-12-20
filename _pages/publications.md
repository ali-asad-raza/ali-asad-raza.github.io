---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 2
---

<style>
html { overflow-x: clip; }
.post-header {
  position: relative;
  isolation: isolate;
  top: -3rem;
  min-height: 255px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 2.5rem 0;
  margin-bottom: -1rem;
  color: #ffffff;
}
/* Header photograph: Brandi Redd, Unsplash (6H9H-tYPUQQ), Unsplash License. */
.post-header::before {
  content: "";
  position: absolute;
  z-index: -1;
  inset: 0 auto 0 50%;
  width: 100vw;
  transform: translateX(-50%);
  background-color: #22394b;
  background-image: linear-gradient(90deg, rgba(16,34,51,.68), rgba(16,34,51,.45), rgba(16,34,51,.68)), url("https://images.unsplash.com/photo-1508169351866-777fc0047ac5?auto=format&fit=crop&w=1920&q=85");
  background-size: cover;
  background-position: center, center 55%;
}
.post-header .post-title {
  color: #ffffff !important;
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 600;
  letter-spacing: .01em;
  text-transform: capitalize;
  margin: 0;
  text-shadow: 0 2px 12px rgba(0,0,0,.38);
}
.post-header .desc { display: none; }
@media (max-width: 575px) {
  .post-header { min-height: 190px; padding: 1.75rem 0; }
}
.publication-year {
  color: var(--global-text-color);
  font-size: 1.15rem;
  font-weight: 600;
  padding-top: .6rem;
  margin-top: 1.4rem;
  border-top: 1px solid var(--global-divider-color);
}
.publication-list {
  padding-left: 1.5rem;
  margin-top: .8rem;
}
.publication-list li {
  padding-left: .3rem;
  margin-bottom: 1.4rem;
  line-height: 1.75;
}
.publication-list .citation-title {
  font-weight: 500;
}
.publication-list .citation-details {
  color: var(--global-text-color);
}
.publication-list .doi-link {
  overflow-wrap: anywhere;
}
</style>

## Journal Articles

<h3 class="publication-year">2026</h3>

<!-- Keep the newest article first; assign each new article the next unused number. -->
<ol class="publication-list" reversed start="1">
  <li value="1">
    <strong>Ali Asad Raza</strong>, Mohammed Aslam, and Jaesun Lee.
    <span class="citation-title">Phase-Based Guided-Wave Imaging in Plates Using Band-Averaged Cross-Spectral Features and RAPID Mapping.</span>
    <span class="citation-details"><em>Structural Control and Health Monitoring</em>, 2026, Volume 2026, Issue 1, Article 3762985.</span>
    <br>
    <a class="doi-link" href="https://doi.org/10.1155/stc/3762985" target="_blank" rel="noopener noreferrer">https://doi.org/10.1155/stc/3762985</a>
  </li>
</ol>
