---
layout: project
title: Fluid-Mechanical Dissection
permalink: /projects/fluid-mechanical-dissection/
description: MAE 3230 — Two-Stage Rotary-Vane Vacuum Pump
technologies: [Fluid Mechanics, Mechanical Dissection, Vacuum Systems, Mathematical Modeling]
---

<style>

/* ===== PAGE LAYOUT ===== */

.fluid-page {
  width: 85vw;
  max-width: 1000px;
  margin-left: 50%;
  transform: translateX(-50%);
  padding: 25px 0 65px;
  font-family: "Helvetica Neue", Arial, sans-serif;
  color: #222;
  text-align: center;
  box-sizing: border-box;
}

.fluid-page * {
  box-sizing: border-box;
}

.fluid-page h1,
.fluid-page h2 {
  font-family: Georgia, "Times New Roman", serif;
  color: #171717;
  letter-spacing: -0.04em;
}

.fluid-page h1 {
  font-size: clamp(38px, 5vw, 58px);
  line-height: 1.1;
  margin: 0 0 16px;
}

.fluid-page h2 {
  font-size: clamp(28px, 3.5vw, 39px);
  font-weight: 400;
  margin: 0 0 18px;
}

.fluid-page h3 {
  font-size: 17px;
  font-weight: 500;
  margin: 20px 0 10px;
}

.fluid-page p {
  max-width: 800px;
  margin: 0 auto 16px;
  font-size: 16px;
  line-height: 1.8;
  color: #444;
}

.fluid-page section {
  margin-bottom: 55px;
}

.fluid-eyebrow {
  display: block;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #999;
  margin-bottom: 12px;
}

/* ===== PROJECT METADATA ===== */

.fluid-meta {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  padding: 18px 0;
  margin: 24px 0 28px;
  border-top: 1px solid #e5e5e5;
  border-bottom: 1px solid #e5e5e5;
}

.fluid-meta-label {
  display: block;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: #999;
  margin-bottom: 5px;
}

.fluid-meta-value {
  font-size: 14px;
  color: #333;
}

/* ===== IMAGES ===== */

.fluid-page figure {
  margin: 24px auto;
}

.fluid-page img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 5px;
}

.fluid-hero {
  max-width: 800px;
}

.fluid-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  margin: 24px auto;
}

.fluid-gallery figure {
  margin: 0;
}

.fluid-slide {
  max-width: 900px;
}

.fluid-slide img,
.fluid-gallery img {
  border: 1px solid #e7e7e7;
}

.fluid-page figcaption {
  margin-top: 10px;
  font-size: 12px;
  line-height: 1.6;
  color: #888;
}

.fluid-page figure a {
  display: block;
  cursor: zoom-in;
}

/* ===== VIDEOS ===== */

.fluid-video {
  position: relative;
  width: 100%;
  max-width: 900px;
  aspect-ratio: 16 / 9;
  margin: 24px auto 12px;
  background: #f5f5f3;
  border-radius: 5px;
  overflow: hidden;
}

.fluid-video iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
}

.fluid-video-link {
  font-size: 13px;
  color: #777;
  text-decoration: underline;
}

/* ===== QUANTITATIVE RESULTS ===== */

.fluid-results {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px;
  margin: 28px auto;
}

.fluid-results.two-column {
  grid-template-columns: repeat(2, minmax(0, 1fr));
  max-width: 800px;
}

.fluid-result {
  padding: 25px 12px;
  background: #f5f5f3;
  border-radius: 5px;
}

.fluid-result-value {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(25px, 3vw, 36px);
  color: #222;
  margin-bottom: 8px;
}

.fluid-result-label {
  display: block;
  font-size: 13px;
  line-height: 1.6;
  color: #666;
}

.fluid-note {
  font-size: 12px !important;
  color: #888 !important;
}

/* ===== EQUATIONS ===== */

.fluid-equation {
  max-width: 800px;
  margin: 20px auto;
  padding: 20px 15px;
  background: #f7f7f5;
  border-radius: 5px;
}

.fluid-equation-label {
  display: block;
  font-size: 11px;
  letter-spacing: 1.2px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 12px;
}

.fluid-equation-math {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(17px, 2.5vw, 25px);
  color: #222;
  line-height: 1.8;
}

/* ===== SKILLS ===== */

.fluid-skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin: 24px auto;
}

.fluid-skill {
  padding: 8px 15px;
  border: 1px solid #dededb;
  border-radius: 4px;
  font-size: 13px;
  color: #555;
}

/* ===== SECTION DIVIDERS ===== */

.fluid-divider {
  width: 60px;
  height: 1px;
  background: #d8d8d8;
  margin: 0 auto 45px;
}

/* ===== MOBILE ===== */

@media (max-width: 700px) {

  .fluid-page {
    width: calc(100% - 36px);
  }

  .fluid-meta {
    gap: 10px;
  }

  .fluid-meta-value {
    font-size: 12px;
  }

  .fluid-gallery {
    grid-template-columns: 1fr;
  }

  .fluid-results {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .fluid-page p {
    font-size: 15px;
  }
}

/* ===== TEAM PERFORMANCE SECTION ===== */

.fluid-team-analysis {
  max-width: 950px;
  margin: 0 auto 65px;
}

.fluid-team-analysis .fluid-results {
  gap: 0;
  padding: 24px 0;
  margin: 30px auto;
  border-top: 1px solid #d8d8d8;
  border-bottom: 1px solid #d8d8d8;
}

.fluid-team-analysis .fluid-result {
  background: transparent;
  border-radius: 0;
  padding: 8px 12px;
  border-right: 1px solid #d8d8d8;
}

.fluid-team-analysis .fluid-result:last-child {
  border-right: none;
}

.fluid-team-analysis .fluid-result-value {
  font-size: clamp(26px, 3.5vw, 40px);
  letter-spacing: -1.5px;
  margin-bottom: 4px;
}

.fluid-unit {
  display: block;
  font-size: 13px;
  color: #888;
  margin-bottom: 12px;
}

.fluid-team-analysis .fluid-gallery {
  gap: 24px;
  align-items: stretch;
}

.fluid-team-analysis .fluid-gallery figure {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 16px;
  text-align: left;
}

.fluid-team-analysis .fluid-gallery img {
  width: 100%;
  aspect-ratio: 3 / 2;
  object-fit: contain;
  border: none;
}

.fluid-team-analysis figcaption {
  border-top: 1px solid #eee;
  padding: 14px 4px 4px;
  color: #777;
  font-size: 13px;
}

.fluid-team-analysis figcaption strong {
  display: block;
  color: #222;
  font-size: 15px;
  font-weight: 500;
  margin-bottom: 5px;
}

@media (max-width: 700px) {
  .fluid-team-analysis .fluid-result:nth-child(2) {
    border-right: none;
  }

  .fluid-team-analysis .fluid-result {
    padding: 18px 10px;
  }
}

/* ===== INDIVIDUAL DISCHARGE ANALYSIS ===== */

.fluid-individual {
  max-width: 950px;
  margin: 0 auto 65px;
}

.fluid-individual .fluid-intro {
  max-width: 750px;
  margin-bottom: 35px;
}

.fluid-analysis-row {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 30px;
  align-items: center;
  padding: 30px 0;
  border-top: 1px solid #d8d8d8;
}

.fluid-analysis-row figure {
  margin: 0;
}

.fluid-analysis-row img {
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  background: #fff;
}

.fluid-analysis-content {
  text-align: left;
}

.fluid-step {
  display: block;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 10px;
}

.fluid-analysis-content h3 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 26px;
  font-weight: 400;
  line-height: 1.2;
  margin: 0 0 15px;
}

.fluid-analysis-content p {
  font-size: 14px;
  line-height: 1.75;
  margin: 0 0 15px;
}

.fluid-analysis-content .fluid-equation {
  background: transparent;
  border-left: 2px solid #999;
  border-radius: 0;
  padding: 10px 15px;
  margin: 18px 0;
  text-align: left;
}

.fluid-analysis-content .fluid-equation-math {
  font-size: clamp(16px, 1.8vw, 22px);
}

.fluid-analysis-content .fluid-equation-label {
  font-size: 10px;
  margin-bottom: 6px;
}

.fluid-findings {
  border-top: 1px solid #d8d8d8;
  padding-top: 30px;
  margin-top: 10px;
}

.fluid-findings-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  max-width: 750px;
  margin: 25px auto;
  padding: 25px 0;
  border-top: 1px solid #d8d8d8;
  border-bottom: 1px solid #d8d8d8;
}

.fluid-finding {
  padding: 10px 25px;
}

.fluid-finding:first-child {
  border-right: 1px solid #d8d8d8;
}

.fluid-finding-number {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 55px;
  letter-spacing: -2px;
  color: #222;
  margin-bottom: 10px;
}

.fluid-finding-title {
  display: block;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 8px;
}

.fluid-finding-description {
  font-size: 13px;
  line-height: 1.6;
  color: #777;
}

@media (max-width: 700px) {
  .fluid-analysis-row {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .fluid-analysis-content {
    text-align: left;
  }

  .fluid-finding {
    padding: 10px;
  }

  .fluid-finding-number {
    font-size: 38px;
  }
}

</style>


<div class="fluid-page">

  <!-- ===== PROJECT OVERVIEW ===== -->

  <section>

    <span class="fluid-eyebrow">
      Cornell University · Fall 2026
    </span>

    <h1>Fluid-Mechanical Dissection</h1>

    <div class="fluid-meta">

      <div>
        <span class="fluid-meta-label">Course</span>
        <span class="fluid-meta-value">
          MAE 3230
        </span>
      </div>

      <div>
        <span class="fluid-meta-label">System</span>
        <span class="fluid-meta-value">
          Rotary-Vane Vacuum Pump
        </span>
      </div>

      <div>
        <span class="fluid-meta-label">Team</span>
        <span class="fluid-meta-value">
          5 Engineers
        </span>
      </div>

    </div>

    <p>
      For our MAE 3230 Fluid Mechanics project,
      my team dissected and analyzed a two-stage,
      oil-sealed rotary-vane vacuum pump to understand
      how its internal components work together
      to create and maintain a vacuum.
    </p>

    <figure class="fluid-hero">

      <img
        src="{{ '/assets/images/vacuum_pump_photo.png' | relative_url }}"
        alt="Rotary-vane vacuum pump"
      >

      <figcaption>
        Two-stage, oil-sealed rotary-vane vacuum pump.
      </figcaption>

    </figure>

  </section>


  <!-- ===== PUMP GEOMETRY ===== -->

  <section>

    <h2>How It Works</h2>

    <p>
      The pump consists of two off-center rotors
      connected by a shared shaft. As the rotors
      turn, sliding vanes create expanding and
      contracting gas pockets that draw in,
      compress, and discharge air.
    </p>

    <figure class="fluid-slide" style="max-width: 550px;">

      <a
        href="{{ '/assets/images/fmd_geometry.png' | relative_url }}"
        target="_blank"
        rel="noopener"
      >
        <img
          src="{{ '/assets/images/fmd_geometry.png' | relative_url }}"
          alt="Two-stage rotary-vane pump geometry and airflow"
          loading="lazy"
        >
      </a>

      <figcaption>
        Team analysis of the pump geometry and
        two-stage operating mechanism.
      </figcaption>

    </figure>

  </section>

    <!-- ===== GAS POCKET VOLUME SIMULATION ===== -->

  <section>

    <h2>Gas Pocket Volume Simulation</h2>

    <p>
      As the rotor turns, the gas pockets between
      the three vanes expand and contract.
      This simulation illustrates how chamber
      volume changes with angular position,
      driving gas intake and compression.
    </p>

    <div class="fluid-video" style="max-width: 600px;">
      <iframe
        src="https://drive.google.com/file/d/1nQ_PUf5BjvnTSjhE1y7oE0c2MvPims_0/preview"
        title="Gas Pocket Volume Simulation"
        loading="lazy"
        allow="autoplay; fullscreen"
        allowfullscreen>
      </iframe>
    </div>

    <p class="fluid-note">
      Gas pocket volume simulation generated using
      Claude as part of our team's geometry analysis.
    </p>

  </section>


  <!-- ===== MECHANICAL DISSECTION ===== -->

  <section>

    <h2>Mechanical Dissection</h2>

    <p>
      Our team disassembled the pump, identified
      its internal mechanisms, and measured key
      components to connect the physical system
      to our fluid mechanics analysis.
    </p>

    <div class="fluid-gallery" style="grid-template-columns: 1fr; max-width: 850px; margin: 24px auto;">

      <figure>

        <a
          href="{{ '/assets/images/fmd_exploded.png' | relative_url }}"
          target="_blank"
          rel="noopener"
        >
          <img
            src="{{ '/assets/images/fmd_exploded.png' | relative_url }}"
            alt="Exploded diagram and disassembled pump components"
            loading="lazy"
          >
        </a>

        <figcaption>
          Exploded assembly and internal components.
        </figcaption>

      </figure>

    </div>

    <div class="fluid-video">

      <iframe
        src="https://drive.google.com/file/d/1BoTR0ygx7-umnwYDB0TK_7d3A4EU5U-g/preview"
        title="Vacuum Pump Mechanical Dissection"
        loading="lazy"
        allow="autoplay; fullscreen"
        allowfullscreen>
      </iframe>

    </div>

    <a
      class="fluid-video-link"
      href="https://drive.google.com/file/d/1BoTR0ygx7-umnwYDB0TK_7d3A4EU5U-g/view?usp=sharing"
      target="_blank"
      rel="noopener noreferrer"
    >
      Watch Mechanical Dissection Video
    </a>

  </section>


  <!-- ===== TEAM ANALYSIS ===== -->

<section class="fluid-team-analysis">

  <h2>Pump Geometry &amp; Performance</h2>

  <p>
    Our team used measured pump geometry to model
    gas pocket volumes, compression, and theoretical
    pumping performance.
  </p>

  <div class="fluid-results">

    <div class="fluid-result">
      <span class="fluid-result-value">2.2</span>
      <span class="fluid-unit">CFM</span>
      <span class="fluid-result-label">
        Theoretical Pumping Speed
      </span>
    </div>

    <div class="fluid-result">
      <span class="fluid-result-value">34.02</span>
      <span class="fluid-unit">mm</span>
      <span class="fluid-result-label">
        Rotor Radius
      </span>
    </div>

    <div class="fluid-result">
      <span class="fluid-result-value">39.28</span>
      <span class="fluid-unit">mm</span>
      <span class="fluid-result-label">
        Cam Ring Radius
      </span>
    </div>

    <div class="fluid-result">
      <span class="fluid-result-value">5.26</span>
      <span class="fluid-unit">mm</span>
      <span class="fluid-result-label">
        Rotor Eccentricity
      </span>
    </div>

  </div>

  <div class="fluid-gallery">

    <figure>
      <a
        href="{{ '/assets/images/fmd_compression.png' | relative_url }}"
        target="_blank"
        rel="noopener"
      >
        <img
          src="{{ '/assets/images/fmd_compression.png' | relative_url }}"
          alt="Rotary-vane pump compression model"
          loading="lazy"
        >
      </a>

      <figcaption>
        <strong>01 / Compression Model</strong>
        Gas pocket geometry and volume changes
        throughout rotor rotation.
      </figcaption>
    </figure>

    <figure>
      <a
        href="{{ '/assets/images/fmd_performance.png' | relative_url }}"
        target="_blank"
        rel="noopener"
      >
        <img
          src="{{ '/assets/images/fmd_performance.png' | relative_url }}"
          alt="Theoretical vacuum pump performance"
          loading="lazy"
        >
      </a>

      <figcaption>
        <strong>02 / Pump Performance</strong>
        Theoretical pressure decay as gas is
        removed from the system.
      </figcaption>
    </figure>

  </div>

  <p class="fluid-note">
    Collaborative team results. Pumping speed and
    pressure decay were theoretically modeled,
    not experimentally validated.
  </p>

</section>


  
<!-- ===== INDIVIDUAL CONTRIBUTIONS ===== -->

<section class="fluid-individual">

  <span class="fluid-eyebrow">
    Individual Contribution
  </span>

  <h2>My Discharge Valve Analysis</h2>

  <p class="fluid-intro">
    While my teammates analyzed pump geometry, intake,
    compression, and overall performance, I focused on
    the discharge stage. I developed a mathematical
    model to determine when the exhaust valve opens
    and how compressed gas exits the chamber.
  </p>


  <!-- ===== VALVE OPENING ===== -->

  <div class="fluid-analysis-row">

    <figure>
      <a
        href="{{ '/assets/images/fmd_discharge.png' | relative_url }}"
        target="_blank"
        rel="noopener"
      >
        <img
          src="{{ '/assets/images/fmd_discharge.png' | relative_url }}"
          alt="My closed and open exhaust valve diagrams"
          loading="lazy"
        >
      </a>

      <figcaption>
        My exhaust valve force diagrams.
      </figcaption>
    </figure>

    <div class="fluid-analysis-content">

      <span class="fluid-step">
        01 / Force Balance
      </span>

      <h3>When Does the Valve Open?</h3>

      <p>
        I developed a force balance to determine
        the chamber pressure required to overcome
        the valve's initial closing resistance.
      </p>

      <div class="fluid-equation">

        <span class="fluid-equation-label">
          Valve Opening Criterion
        </span>

        <span class="fluid-equation-math">
          P<sub>c</sub> &gt; P<sub>d</sub>
          + F<sub>0</sub>/A<sub>eff</sub>
        </span>

      </div>

      <p>
        Once the gas pocket reaches the exhaust port,
        the valve opens when the pressure force
        exceeds its closing resistance, allowing
        compressed gas to escape.
      </p>

    </div>

  </div>


  <!-- ===== DISCHARGE FLOW ===== -->

  <div class="fluid-analysis-row">

    <figure>
      <a
        href="{{ '/assets/images/fmd_mass_flow.png' | relative_url }}"
        target="_blank"
        rel="noopener"
      >
        <img
          src="{{ '/assets/images/fmd_mass_flow.png' | relative_url }}"
          alt="My moving control volume diagram"
          loading="lazy"
        >
      </a>

      <figcaption>
        My moving control volume during discharge.
      </figcaption>
    </figure>

    <div class="fluid-analysis-content">

      <span class="fluid-step">
        02 / Fluid Mechanics
      </span>

      <h3>Modeling Discharge Flow</h3>

      <p>
        I applied Reynolds Transport Theorem to
        account for the changing volume and density
        of the gas pocket during discharge.
      </p>

      <div class="fluid-equation">

        <span class="fluid-equation-label">
          Conservation of Mass
        </span>

        <span class="fluid-equation-math">
          V(d&rho;<sub>c</sub>/dt)
          + &rho;<sub>c</sub>(dV/dt)
          = &minus;ṁ<sub>out</sub>
        </span>

      </div>

      <p>
        Using Bernoulli's equation and continuity,
        I approximated the discharge mass flow rate.
      </p>

      <div class="fluid-equation">

        <span class="fluid-equation-label">
          Discharge Mass Flow Rate
        </span>

        <span class="fluid-equation-math">
          ṁ<sub>out</sub> &asymp;
          C<sub>d</sub>A<sub>o</sub>
          &radic;[2&rho;(P<sub>c</sub> &minus; P<sub>d</sub>)]
        </span>

      </div>

    </div>

  </div>


  <!-- ===== ENGINEERING FINDINGS ===== -->

  <div class="fluid-findings">

    <span class="fluid-eyebrow">
      03 / Engineering Findings
    </span>

    <h2>Geometry Matters</h2>

    <p>
      My model predicts that discharge mass flow
      is more sensitive to changes in valve opening
      area than to proportional changes in pressure
      difference.
    </p>

    <div class="fluid-findings-grid">

      <div class="fluid-finding">

        <span class="fluid-finding-number">
          2&times;
        </span>

        <span class="fluid-finding-title">
          Double the Opening Area
        </span>

        <span class="fluid-finding-description">
          Predicted doubling of discharge mass flow.
        </span>

      </div>

      <div class="fluid-finding">

        <span class="fluid-finding-number">
          +41%
        </span>

        <span class="fluid-finding-title">
          Double the Pressure Difference
        </span>

        <span class="fluid-finding-description">
          Predicted increase in discharge mass flow.
        </span>

      </div>

    </div>

    <p class="fluid-note">
      Theoretical predictions assuming quasi-steady
      flow, small density changes across the valve,
      and all other parameters held constant.
      Larger pressure ratios require a compressible
      flow model.
    </p>

  </div>

</section>



  <!-- ===== FINAL FMD VIDEO ===== -->

  <section>

    <span class="fluid-eyebrow">
      Final Team Presentation
    </span>

    <h2>Fluid Mechanics Analysis</h2>

    <p>
      Our final presentation combines each team
      member's analysis to explain the fluid
      mechanics behind the vacuum pump.
    </p>

    <div class="fluid-video">

      <iframe
        src="https://www.youtube.com/embed/VFLgb_qj3Gg"
        title="Final Vacuum Pump Fluid Mechanics Analysis"
        loading="lazy"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        allowfullscreen>
      </iframe>

    </div>

    <a
      class="fluid-video-link"
      href="https://www.youtube.com/watch?v=VFLgb_qj3Gg"
      target="_blank"
      rel="noopener noreferrer"
    >
      Watch Full Presentation on YouTube
    </a>

  </section>


  <!-- ===== KEY TAKEAWAYS ===== -->

  <section>

    <h2>Key Takeaways</h2>

    <p>
      This project strengthened my ability to
      translate a physical mechanical system
      into a mathematical model. I gained
      experience defining moving control volumes,
      making engineering assumptions, and
      evaluating how individual component geometry
      influences overall system performance.
    </p>

    <div class="fluid-skills">

      <span class="fluid-skill">
        Fluid Mechanics
      </span>

      <span class="fluid-skill">
        Mathematical Modeling
      </span>

      <span class="fluid-skill">
        Mechanical Dissection
      </span>

      <span class="fluid-skill">
        Control Volume Analysis
      </span>

      <span class="fluid-skill">
        Engineering Analysis
      </span>

      <span class="fluid-skill">
        Technical Communication
      </span>

    </div>

  </section>


  <!-- ===== TEAM PHOTO ===== -->

  <section>

    <h2>Meet the Team</h2>

    <figure style="max-width: 850px;">

      <img
        src="{{ '/assets/images/fluids_team.jpeg' | relative_url }}"
        alt="MAE 3230 Fluid Mechanics project team"
        loading="lazy"
      >

      <figcaption>
        Anya Besana, Ryan Cruz, Azra Ozgen,
        Alex Rokkos, and Jenny Wu.
        <br>
        MAE 3230 · Fall 2026
      </figcaption>

    </figure>

  </section>

</div>
