---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 1
---

<style>
html { overflow-x: clip; }
.post-header { position: relative; isolation: isolate; top: -3rem; min-height: 255px; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 2.5rem 0; margin-bottom: -1rem; color: #fff; }
.post-header::before { content: ""; position: absolute; z-index: -1; inset: 0 auto 0 50%; width: 100vw; transform: translateX(-50%); background-color: #22394b; background-image: linear-gradient(90deg,rgba(12,32,47,.71),rgba(12,32,47,.46),rgba(12,32,47,.71)),url("https://upload.wikimedia.org/wikipedia/commons/6/66/NDI%3B_Exposing_the_cracks_%285123802%29.jpg"); background-size: cover; background-position: center, center 60%; }
.post-header .post-title { color: #fff !important; font-size: clamp(2rem,4vw,3rem); font-weight: 600; letter-spacing: .01em; margin: 0; text-shadow: 0 2px 12px rgba(0,0,0,.38); }
.post-header .desc { display: none; }
.research-intro { font-size: 1.05rem; line-height: 1.8; margin: 0 0 2rem; }
.research-area { padding: 0 0 1.15rem; margin: 2.1rem 0 1.8rem; border: 0; }
.research-area > h2 { position: relative; isolation: isolate; padding: 1.15rem 0; font-size: clamp(1.2rem, 2vw, 1.5rem); font-weight: 600; line-height: 1.4; margin: 0 0 1.45rem; color: var(--global-text-color); }
.research-area > h2::before { content: ""; position: absolute; z-index: -1; inset: 0 auto 0 50%; width: 100vw; transform: translateX(-50%); background-color: var(--global-bg-color); background-color: color-mix(in srgb, var(--global-bg-color) 92%, #50728a 8%); border-block: 1px solid var(--global-divider-color); }
.research-area + .research-area { margin-top: 2.5rem; }
@media (max-width: 575px) { .research-area { margin-top: 1.5rem; } .research-area > h2 { padding: .95rem 0; margin-bottom: 1.1rem; } .research-area + .research-area { margin-top: 1.8rem; } }
.research-area p { line-height: 1.75; margin: 0 0 .6rem; }
.research-area ul { margin-bottom: 0; line-height: 1.75; }
.research-process { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: .65rem; margin: 1rem 0 1.8rem; }
.research-step { border: 1px solid var(--global-divider-color); border-top: 3px solid #367a97; border-radius: 5px; padding: .8rem .65rem; text-align: center; font-size: .95rem; font-weight: 500; background-color: var(--global-bg-color); }
.research-credit { margin-top: 1.2rem; font-size: .75rem; color: var(--global-text-color-light); }
@media(max-width: 575px) { .post-header { min-height:190px; padding:1.75rem 0; } .research-process { grid-template-columns: repeat(2,minmax(0,1fr)); } }

.research-gallery { display:grid; grid-template-columns:repeat(6,minmax(0,1fr)); gap:1.25rem; margin:1.5rem 0 1rem; }
.research-gallery figure { grid-column:span 2; margin:0; min-width:0; }
.research-gallery figure:nth-child(n+4) { grid-column:span 3; }
.research-gallery a.figure-link { display:block; background:#fff; border:1px solid var(--global-divider-color); border-radius:4px; padding:.55rem; overflow:hidden; }
.research-gallery img { display:block; width:100%; height:245px; object-fit:contain; }
.research-gallery figure:nth-child(n+4) img { height:310px; }
.research-gallery figcaption { color:var(--global-text-color); font-size:.86rem; line-height:1.45; margin:.5rem 0 0; text-align:center; }
.research-gallery-source { font-size:.83rem; line-height:1.65; margin-bottom:1rem; }
@media(max-width:767px){ .research-gallery {grid-template-columns:repeat(2,minmax(0,1fr));} .research-gallery figure,.research-gallery figure:nth-child(n+4){grid-column:span 1;} .research-gallery img,.research-gallery figure:nth-child(n+4) img{height:220px;} }
@media(max-width:480px){ .research-gallery{grid-template-columns:1fr;} .research-gallery img,.research-gallery figure:nth-child(n+4) img{height:auto;max-height:320px;} }
</style>

<p class="research-intro">My research focuses on non-destructive evaluation (NDE) and structural health monitoring (SHM), combining ultrasonic guided-wave physics, signal processing, numerical modelling, and physics-informed machine learning to investigate defect detection, localization, and characterization in engineering structures.</p>

<div class="research-process" aria-label="Research workflow">
  <div class="research-step">Ultrasonic sensing</div>
  <div class="research-step">Signal analysis</div>
  <div class="research-step">Physics-based modelling</div>
  <div class="research-step">Defect imaging</div>
</div>

<section class="research-area">
  <h2>Ultrasonic Guided Waves and Structural Health Monitoring</h2>
  <p>Investigation of Lamb-wave propagation, interactions with defects, and guided-wave sensing in plate-like structures for non-destructive inspection and structural assessment.</p>
  <ul>
    <li>Piezoelectric transducer arrays and guided-wave measurements</li>
    <li>Wave dispersion, reflection, scattering, and mode behavior</li>
  </ul>
</section>

<section class="research-area">
  <h2>Phase-Based Signal Processing and Defect Imaging</h2>
<div class="research-gallery" aria-label="Selected figures from my published research">
  <figure>
    <a class="figure-link" href="https://www.researchgate.net/publication/412354328/figure/fig1/AS:11431282359661806@1787033693582/Schematic-of-the-numerical-model-geometry-showing-a-square-aluminum-plate-with-a_W640.jpg" target="_blank" rel="noopener"><img src="https://www.researchgate.net/publication/412354328/figure/fig1/AS:11431282359661806@1787033693582/Schematic-of-the-numerical-model-geometry-showing-a-square-aluminum-plate-with-a_W640.jpg" alt="Numerical model and circular sensor layout" referrerpolicy="no-referrer" decoding="async"></a>
    <figcaption><strong>Figure 1.</strong> Numerical model and circular sensor layout</figcaption>
  </figure>
  <figure>
    <a class="figure-link" href="https://www.researchgate.net/publication/412354328/figure/fig8/AS:11431282359507217@1787033698553/Reduced-sensor-array-configurations-for-the-10mm-defect-case-a-16-sensor-array-with_W640.jpg" target="_blank" rel="noopener"><img src="https://www.researchgate.net/publication/412354328/figure/fig8/AS:11431282359507217@1787033698553/Reduced-sensor-array-configurations-for-the-10mm-defect-case-a-16-sensor-array-with_W640.jpg" alt="Reduced sensor configurations" referrerpolicy="no-referrer" decoding="async"></a>
    <figcaption><strong>Figure 8.</strong> Reduced sensor configurations</figcaption>
  </figure>
  <figure>
    <a class="figure-link" href="https://www.researchgate.net/publication/412354328/figure/fig15/AS:11431282359514570@1787033702700/Experimental-setup-showing-the-circular-PZT-sensor-array-bonded-to-the-aluminum-plate_W640.jpg" target="_blank" rel="noopener"><img src="https://www.researchgate.net/publication/412354328/figure/fig15/AS:11431282359514570@1787033702700/Experimental-setup-showing-the-circular-PZT-sensor-array-bonded-to-the-aluminum-plate_W640.jpg" alt="Experimental setup and acquisition system" referrerpolicy="no-referrer" decoding="async"></a>
    <figcaption><strong>Figure 15.</strong> Experimental setup and acquisition system</figcaption>
  </figure>
  <figure>
    <a class="figure-link" href="https://www.researchgate.net/publication/412354328/figure/fig3/AS:11431282359310518@1787033694414/a-Time-domain-comparison-of-the-reference-and-defective-signals-for-path-T1-R19_W640.jpg" target="_blank" rel="noopener"><img src="https://www.researchgate.net/publication/412354328/figure/fig3/AS:11431282359310518@1787033694414/a-Time-domain-comparison-of-the-reference-and-defective-signals-for-path-T1-R19_W640.jpg" alt="Phase shift and BACP feature analysis" referrerpolicy="no-referrer" decoding="async"></a>
    <figcaption><strong>Figure 3.</strong> Phase shift and BACP feature analysis</figcaption>
  </figure>
  <figure>
    <a class="figure-link" href="https://www.researchgate.net/publication/412354328/figure/fig5/AS:11431282359514552@1787033696017/Localization-results-for-Damage-Case-1-10mm-defect-a-maximum-BACP-paths-from-all_W640.jpg" target="_blank" rel="noopener"><img src="https://www.researchgate.net/publication/412354328/figure/fig5/AS:11431282359514552@1787033696017/Localization-results-for-Damage-Case-1-10mm-defect-a-maximum-BACP-paths-from-all_W640.jpg" alt="BACP-guided RAPID localization results" referrerpolicy="no-referrer" decoding="async"></a>
    <figcaption><strong>Figure 5.</strong> BACP-guided RAPID localization results</figcaption>
  </figure>
</div>
<p class="research-gallery-summary" style="text-align:center;font-size:1.15rem;line-height:1.6;margin:1.3rem 0 .7rem;"><strong>Phase-based guided-wave imaging for defect localization in plate structures – combining band-averaged cross-spectral phase features with RAPID probabilistic mapping to achieve compact, high-contrast localization with lower error and reduced sensitivity to amplitude and time-of-flight variations.</strong></p>
<p class="research-gallery-source" style="text-align:center;">Figures: <a href="https://doi.org/10.1155/stc/3762985">Raza, Aslam &amp; Lee (2026)</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></p>
  <p class="mt-3"><a href="{{ '/publications/' | relative_url }}">Related journal article</a></p>
</section>

<section class="research-area">
  <h2>Computational Mechanics and Numerical Simulation</h2>
  <p>Finite element modelling of elastic-wave propagation and wave–defect interactions to support the development and evaluation of ultrasonic inspection methods.</p>
  <ul>
    <li>Numerical simulation of Lamb waves in plate structures</li>
    <li>Comparison of numerical and experimental ultrasonic responses</li>
  </ul>
</section>

<section class="research-area">
  <h2>Physics-Informed Machine Learning and Inverse Problems</h2>
  <p>Research into physics-guided machine learning and inverse modelling for reconstructing defect locations and improving ultrasonic imaging from limited sensing measurements.</p>
  <ul>
    <li>Integration of wave propagation physics with neural networks</li>
    <li>Inverse scattering and data-driven defect characterization</li>
  </ul>
</section>

<p class="research-credit">Banner photograph: illustrative ultrasonic inspection, <a href="https://commons.wikimedia.org/wiki/File:NDI;_Exposing_the_cracks_(5123802).jpg">U.S. Air Force / Alexandria Lee</a> (public domain).</p>
