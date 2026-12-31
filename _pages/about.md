---
layout: about
title: home
permalink: /
subtitle: Graduate Researcher · Smart Manufacturing Engineering · Changwon National University, South Korea

profile:
  align: right
  image: ali_asad_raza.jpg
  image_circular: false
  more_info: >
    <p>NDE &amp; SHM Laboratory</p>
    <p>Changwon National University</p>
    <p>South Korea</p>

selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<style>
  html {
    --portfolio-bg: #ffffff;
    --portfolio-text: #243348;
    --portfolio-heading: #173451;
    --portfolio-muted: #536376;
    --portfolio-subtitle: #405e77;
    --portfolio-accent: #176087;
    --portfolio-border: #dce5ed;
    --portfolio-footer: #f1f5f8;
    --portfolio-hero: radial-gradient(ellipse at 90% 20%, rgba(120, 180, 210, .30), transparent 50%), radial-gradient(ellipse at 75% 110%, rgba(49, 121, 170, .14), transparent 45%), linear-gradient(110deg, #f7fafc 0%, #e9f3fa 55%, #d5e8f3 100%);
    overflow-x: clip;
  }
  html[data-theme="dark"] {
    --portfolio-bg: #1c1c1d;
    --portfolio-text: #e0e7ee;
    --portfolio-heading: #f3f7fb;
    --portfolio-muted: #a9b8c8;
    --portfolio-subtitle: #ccdfed;
    --portfolio-accent: #79c5eb;
    --portfolio-border: #394653;
    --portfolio-footer: #252c34;
    --portfolio-hero: radial-gradient(ellipse at 90% 20%, rgba(86, 181, 198, .18), transparent 50%), linear-gradient(110deg, #122c45 0%, #205377 65%, #296b80 100%);
  }
  body { background-color: var(--portfolio-bg); color: var(--portfolio-text); }
  .navbar { background-color: var(--portfolio-bg); border-bottom: 1px solid var(--portfolio-border); }
  .post a, footer a { color: var(--portfolio-accent); }
  .navbar .nav-item.active .nav-link, .navbar .nav-link.active { color: var(--portfolio-accent); }
  .post-header {
    position: relative;
    isolation: isolate;
    top: -3rem;
    min-height: 255px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    color: var(--portfolio-heading);
    padding: 3rem 0;
    margin-bottom: -1rem;
  }
  .post-header::before {
    content: "";
    position: absolute;
    z-index: -1;
    inset: 0 auto 0 50%;
    width: 100vw;
    transform: translateX(-50%);
    /* Aircraft engine and wing photograph */
    background-color: #18364b;
    background-image: linear-gradient(90deg, rgba(8,20,32,.56) 0%, rgba(8,20,32,.42) 65%, rgba(8,20,32,.18) 100%), url("/assets/img/home-banner.jpg");
    background-size: cover;
    background-position: center, center 50%;
    border-bottom: 1px solid var(--portfolio-border);
  }
  .post-header .post-title {
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 650;
    letter-spacing: -.025em;
    color: #fff !important;
    text-shadow: 0 2px 5px rgba(0,0,0,.65);
    margin-bottom: .7rem;
  }
  .post-header .post-title span { color: inherit; }
  .post-header .desc { color: #fff !important; font-size: clamp(1rem, 1.6vw, 1.1rem); font-weight: 550; text-shadow: 0 1px 4px rgba(0,0,0,.8); margin-bottom: 0; line-height: 1.55; }
  .post article { line-height: 1.75; color: var(--portfolio-text); }
  .post article h2 { color: var(--portfolio-heading); font-size: 1.5rem; font-weight: 600; letter-spacing: -.015em; }
  .profile { max-width: 230px; }
  .post article .profile.float-right { float: right !important; margin: 0 0 1rem 1.25rem; }
  @media (max-width: 575px) {
    .post article .profile.float-right { float: none !important; width: 100%; max-width: 230px; margin: 0 auto 1.25rem; }
  }
  .profile img { border: 1px solid var(--portfolio-border); border-radius: 8px; box-shadow: 0 8px 22px rgba(27, 60, 86, .09); }
  .profile .more-info { font-family: inherit; font-size: .87rem; line-height: 1.5; color: var(--portfolio-muted); }
  .profile .more-info p { margin: .2rem 0; text-align: left; }
  .academic-home-section { clear: both; padding-top: 1.6rem; margin-top: 1.8rem; border-top: 1px solid var(--portfolio-border); }
  .academic-home-section h2 { margin-bottom: 1rem; }
  .home-quick-links { display:flex; flex-wrap:wrap; gap:.5rem 1.25rem; margin:1rem 0 0; }
  .home-quick-links a { font-weight:500; }
  .research-visual-grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:1rem; align-items:start; }
  .research-visual-card { min-width:0; margin:0; }
  .research-visual-card svg, .research-visual-card img { display:block; width:100%; height:auto; border:1px solid var(--portfolio-border); border-radius:9px; overflow:hidden; background:#f5f8fa; }
  .research-visual-card figcaption { margin:.6rem 0 0; font-size:1rem; font-weight:500; line-height:1.4; color:var(--portfolio-heading); }
  .research-visual-note { color:var(--portfolio-muted); font-size:.82rem; margin:.85rem 0 1rem; }
  .research-related { margin:0; line-height:1.75; }
  @media (max-width: 650px) { .research-visual-grid { grid-template-columns:1fr; gap:1.4rem; } .research-visual-card { max-width:420px; } }
  .research-interests { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: .65rem 1.6rem; padding-left: 1.2rem; }
  .research-interests li::marker { color: var(--portfolio-accent); }
  .academic-detail { margin-bottom: 1.2rem; }
  .academic-detail p { margin: .25rem 0; }
  footer { background: var(--portfolio-footer); color: var(--portfolio-muted); border-top: 1px solid var(--portfolio-border); }
  @media (max-width: 575px) {
    .post-header { min-height: 210px; padding: 2rem 0; }
    .research-interests { grid-template-columns: 1fr; }
  }
  .experience-present { color: #147a45; font-weight: 600; }
  html[data-theme="dark"] .experience-present { color: #86d9a3; }
</style>

## Hi, I'm Asad, a Graduate Researcher

I am currently completing my master's degree in Mechatronics (Smart Manufacturing) at Changwon National University, South Korea, where I conduct research in the Non-Destructive Evaluation and Structural Health Monitoring (NDE & SHM) Laboratory.

My research is driven by an interest in how ultrasonic guided waves interact with defects and how those signals can help us locate and characterize damage in structures. I combine wave propagation physics, signal processing, finite element simulations, and experimental validation. I am also exploring physics-informed machine learning and inverse methods for more accurate defect imaging.

<p class="home-quick-links"><a href="/research/">Research Highlights</a><a href="/publications/">Publications</a><a href="/cv/">CV</a><a href="/contact/">Contact</a></p>

<section class="academic-home-section">
  <h2>Research Interests</h2>
  <div class="research-visual-grid">
<figure class="research-visual-card"><img src="/assets/img/research-interest-1.webp" alt="Piezo-actuator and piezo-sensors on a thin plate showing ultrasonic guided waves" width="720" height="488"><figcaption>Ultrasonic Guided Waves</figcaption></figure>
<figure class="research-visual-card"><img src="/assets/img/research-interest-2.webp" alt="Two-dimensional three-defect localization map from my research with actual defect outlines and normalized magnitude color bar" width="720" height="488"><figcaption>Defect Localization and Imaging</figcaption></figure>
    <figure class="research-visual-card"><svg viewBox="0 0 420 285" role="img" aria-label="Conceptual physics-informed neural network with coordinate inputs, scattering prediction and physics-constrained loss" xmlns="http://www.w3.org/2000/svg"><defs><marker id="riArrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#54788c"/></marker></defs><rect width="420" height="285" fill="#f5f8fa"/><rect x="20" y="35" width="225" height="194" rx="9" fill="#e8f0f5" stroke="#b2c6d5"/><g stroke="#9ab2c5" stroke-width="1.15" opacity=".85"><line x1="50" y1="90" x2="105" y2="65"/><line x1="50" y1="90" x2="105" y2="112"/><line x1="50" y1="90" x2="105" y2="159"/><line x1="50" y1="90" x2="105" y2="206"/><line x1="50" y1="135" x2="105" y2="65"/><line x1="50" y1="135" x2="105" y2="112"/><line x1="50" y1="135" x2="105" y2="159"/><line x1="50" y1="135" x2="105" y2="206"/><line x1="50" y1="180" x2="105" y2="65"/><line x1="50" y1="180" x2="105" y2="112"/><line x1="50" y1="180" x2="105" y2="159"/><line x1="50" y1="180" x2="105" y2="206"/><line x1="105" y1="65" x2="160" y2="65"/><line x1="105" y1="65" x2="160" y2="112"/><line x1="105" y1="65" x2="160" y2="159"/><line x1="105" y1="65" x2="160" y2="206"/><line x1="105" y1="112" x2="160" y2="65"/><line x1="105" y1="112" x2="160" y2="112"/><line x1="105" y1="112" x2="160" y2="159"/><line x1="105" y1="112" x2="160" y2="206"/><line x1="105" y1="159" x2="160" y2="65"/><line x1="105" y1="159" x2="160" y2="112"/><line x1="105" y1="159" x2="160" y2="159"/><line x1="105" y1="159" x2="160" y2="206"/><line x1="105" y1="206" x2="160" y2="65"/><line x1="105" y1="206" x2="160" y2="112"/><line x1="105" y1="206" x2="160" y2="159"/><line x1="105" y1="206" x2="160" y2="206"/><line x1="160" y1="65" x2="215" y2="111"/><line x1="160" y1="65" x2="215" y2="159"/><line x1="160" y1="112" x2="215" y2="111"/><line x1="160" y1="112" x2="215" y2="159"/><line x1="160" y1="159" x2="215" y2="111"/><line x1="160" y1="159" x2="215" y2="159"/><line x1="160" y1="206" x2="215" y2="111"/><line x1="160" y1="206" x2="215" y2="159"/></g><circle cx="50" cy="90" r="12" fill="#fff" stroke="#326079" stroke-width="1.4"/><circle cx="50" cy="135" r="12" fill="#fff" stroke="#326079" stroke-width="1.4"/><circle cx="50" cy="180" r="12" fill="#fff" stroke="#326079" stroke-width="1.4"/><circle cx="105" cy="65" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="105" cy="112" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="105" cy="159" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="105" cy="206" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="160" cy="65" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="160" cy="112" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="160" cy="159" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="160" cy="206" r="11" fill="#b2d1e6" stroke="#326079" stroke-width="1.4"/><circle cx="215" cy="111" r="11" fill="#8ccac5" stroke="#326079" stroke-width="1.4"/><circle cx="215" cy="159" r="11" fill="#8ccac5" stroke="#326079" stroke-width="1.4"/><g font-family="Arial,sans-serif" fill="#233e53" text-anchor="middle" font-size="12"><text x="50" y="94">x</text><text x="50" y="139">y</text><text x="50" y="184">f</text><text x="133" y="23" font-weight="bold">Neural network</text><text x="215" y="115" font-size="10">Re</text><text x="215" y="163" font-size="10">Im</text></g><g fill="none" stroke="#54788c" stroke-width="1.6" marker-end="url(#riArrow)"><path d="M228 111H250V67H267"/><path d="M228 159H250V67H267"/><path d="M334 91V115"/><path d="M334 160V179"/><path d="M334 219V253H133V230"/></g><g font-family="Arial,sans-serif" text-anchor="middle" font-size="12" fill="#244257"><rect x="268" y="43" width="132" height="48" rx="5" fill="#e0f0ed" stroke="#80b6ad"/><text x="334" y="62" font-weight="bold">Scattering field</text><text x="334" y="77">Prediction</text><rect x="268" y="116" width="132" height="44" rx="5" fill="#e5ecf4" stroke="#9cb6d0"/><text x="334" y="134" font-weight="bold">Wave model</text><text x="334" y="149">Physics constraint</text><rect x="268" y="180" width="132" height="39" rx="5" fill="#faead7" stroke="#d7b586"/><text x="334" y="204" font-weight="bold">Constrained loss</text><text x="230" y="268" font-size="11">Optimize network weights</text></g></svg><figcaption>Physics-Informed Machine Learning</figcaption></figure>
  </div>
  <p class="research-visual-note">Guided-wave schematic and defect localization result from my research; neural network shown as a conceptual illustration.</p>
  <p class="research-related"><strong>Related interests:</strong> Structural Health Monitoring · Non-Destructive Evaluation · Lamb Waves · Signal Processing · Finite Element Analysis · Inverse Problems</p>
</section>

<section class="academic-home-section">
  <h2>Education</h2>
  <div class="academic-detail">
    <strong>M.Sc. in Mechatronics (Smart Manufacturing)</strong>
    <p>Changwon National University, South Korea · Expected February 2027</p>
    <p>Thesis Title: Guided-Wave-Based Accurate Defect Imaging Using Phase-Based Features and Neural Coherent Scattering Inversion</p>
  </div>
  <div class="academic-detail">
    <strong>Bachelor's in Mechanical Engineering</strong>
    <p>Superior College Lahore, Pakistan · 2019–2023</p>
    <p>Final-Year Project: Design, Manufacturing, and Testing of Tractor Engine Connecting Rods.</p>
  </div>
</section>

<section class="academic-home-section">
  <h2>Research Experience</h2>
  <div class="academic-detail">
    <strong>Graduate Researcher</strong>
    <p>NDE &amp; SHM Laboratory, Changwon National University · Sep 2024 – <span class="experience-present">Present</span></p>
    <p>Ultrasonic guided-wave imaging, experimental investigations, finite element simulations, and physics-informed inverse methods for structural defect localization.</p>
  </div>
</section>

<section class="academic-home-section">
  <h2>Scholarships</h2>
  <p>BK21 competitive fully funded M.Sc. scholarship, Changwon National University (2024–2026).</p>
</section>
