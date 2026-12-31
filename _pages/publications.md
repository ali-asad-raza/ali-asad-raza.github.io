---
layout: page
permalink: /publications/
title: Publications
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
  background-image: linear-gradient(90deg, rgba(16,34,51,.68), rgba(16,34,51,.45), rgba(16,34,51,.68)), url("/assets/img/open-book.avif");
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
.publication-jump { display:flex; flex-wrap:wrap; gap:.65rem 1.2rem; margin:0 0 1.8rem; padding-bottom:1rem; border-bottom:1px solid var(--global-divider-color); }
.publication-jump a { font-weight:500; }
.publication-section { scroll-margin-top:5rem; }
.publication-section + .publication-section { margin-top:2.6rem; padding-top:1.5rem; border-top:1px solid var(--global-divider-color); }
.publication-section h2 { font-size:1.5rem; font-weight:600; margin-bottom:.8rem; }
.publication-list { overflow-wrap:anywhere; }
</style>

<nav class="publication-jump" aria-label="Publication sections">
  <a href="#journal-articles">Journal Articles</a>
  <a href="#conference-presentations">Conference Presentations</a>
  <a href="https://scholar.google.com/citations?user=CypdlrUAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Google Scholar</a>
</nav>

<section class="publication-section" id="journal-articles">
<h2>Journal Articles</h2>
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
</section>

<section class="publication-section" id="conference-presentations">
<h2>Conference Presentations</h2>
<h3 class="publication-year">2026</h3>
<!-- Keep the newest presentation first; assign each new entry the next unused number. -->
<ol class="publication-list" reversed start="4">
<li value="4"><strong>Phase-Based Guided Wave Imaging for Defect Localization in Plate Structures</strong><br>KSMPE, South Korea &middot; April 2026 &middot; Oral presentation &nbsp; <a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12859588" target="_blank" rel="noopener noreferrer">Proceedings (DBpia) <i class="fas fa-external-link-alt" aria-hidden="true"></i></a></li>
</ol>

<h3 class="publication-year">2025</h3>
<ol class="publication-list" reversed start="3">
<li value="3"><strong>Lamb Wave Phase Response Analysis for Defect Localization in Plate Structures</strong><br>ASPEN, Taiwan &middot; November 2025 &middot; Oral presentation &nbsp; <a href="https://aspen2025.org/" target="_blank" rel="noopener noreferrer">Conference website <i class="fas fa-external-link-alt" aria-hidden="true"></i></a></li>
<li value="2"><strong>A Phase-Driven Ultrasonic Wave Imaging Framework for Defect Localization in Plate-Like Structures</strong><br>KSNT, South Korea &middot; November 2025 &middot; Oral presentation</li>
<li value="1"><strong>Lamb Wave Phase Response Analysis for Defect Localization in Plates and Future Directions in Ultrasonic Visualization Using Machine Learning</strong><br>KSNT, South Korea &middot; May 2025 &middot; Poster presentation &nbsp; <a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12265503" target="_blank" rel="noopener noreferrer">Proceedings (DBpia) <i class="fas fa-external-link-alt" aria-hidden="true"></i></a></li>
</ol>
</section>
