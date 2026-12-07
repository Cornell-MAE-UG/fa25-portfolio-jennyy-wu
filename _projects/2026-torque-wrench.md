---
layout: project
title: Torque Wrench Design & Structural Analysis
permalink: /projects/torque-wrench/
description: Mechanical Design, Material Selection & Finite Element Analysis
technologies: [Fusion 360, ANSYS, MATLAB, Granta, Material Selection, Fracture Mechanics, Fatigue Analysis]
---

<style>

/* ===== PAGE STYLING ===== */

.wrench-page {
  width: 85vw;
  max-width: 900px;
  margin-left: 50%;
  transform: translateX(-50%);
  padding: 20px 0 60px;
  font-family: "Helvetica Neue", Arial, sans-serif;
  color: #222;
  text-align: center;
  box-sizing: border-box;
}

.wrench-page * {
  box-sizing: border-box;
}

.wrench-page h1,
.wrench-page h2 {
  font-family: Georgia, "Times New Roman", serif;
  color: #171717;
  letter-spacing: -0.04em;
}

.wrench-page h1 {
  font-size: clamp(38px, 5vw, 54px);
  line-height: 1.15;
  margin: 0 0 16px;
}

.wrench-page h2 {
  font-size: clamp(28px, 3.5vw, 38px);
  font-weight: 400;
  margin: 0 0 18px;
}

.wrench-page h3 {
  font-size: 18px;
  font-weight: 600;
  margin: 28px 0 14px;
}

.wrench-page p {
  max-width: 800px;
  margin: 0 auto 16px;
  font-size: 16px;
  line-height: 1.85;
  color: #444;
}

.wrench-page section {
  margin-bottom: 48px;
}

/* ===== PROJECT INFORMATION ===== */

.wrench-meta {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 20px;
  padding: 18px 0;
  margin: 24px 0 30px;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.wrench-meta-label {
  display: block;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 6px;
}

.wrench-meta-value {
  font-size: 14px;
  line-height: 1.6;
  color: #333;
}

/* ===== IMAGES ===== */

.wrench-page figure {
  margin: 22px auto;
}

.wrench-page img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 5px;
}

.wrench-hero {
  max-width: 680px;
}

.wrench-cover {
  width: 100%;
  max-width: 850px;
  margin: 26px auto;
}

.wrench-cover img {
  width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 8px;
}

.wrench-page figcaption {
  margin-top: 9px;
  font-size: 12px;
  line-height: 1.6;
  color: #888;
}

.wrench-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  max-width: 850px;
  margin: 22px auto;
}

.wrench-gallery figure {
  margin: 0;
}

.wrench-gallery img {
  width: 100%;
  height: 260px;
  object-fit: contain;
}

/* ===== RESULT HIGHLIGHTS ===== */

.wrench-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin: 28px auto;
  max-width: 800px;
}

.wrench-stat {
  padding: 18px 8px;
  border-top: 1px solid #d8d8d8;
  border-bottom: 1px solid #d8d8d8;
}

.wrench-stat-value {
  display: block;
  font-family: Georgia, serif;
  font-size: 32px;
  color: #526d60;
  margin-bottom: 7px;
}

.wrench-stat-label {
  display: block;
  font-size: 12px;
  line-height: 1.5;
  color: #666;
}

/* ===== TABLES ===== */

.wrench-table-wrap {
  max-width: 800px;
  margin: 24px auto;
  overflow-x: auto;
}

.wrench-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
  color: #444;
  background: transparent;
}

.wrench-table th {
  font-weight: 600;
  color: #222;
  padding: 13px 10px;
  border-bottom: 2px solid #ccc;
  background: transparent;
}

.wrench-table td {
  padding: 13px 10px;
  border-bottom: 1px solid #ddd;
  background: transparent;
}

.wrench-table tr {
  background: transparent !important;
}

.wrench-table th:first-child,
.wrench-table td:first-child {
  text-align: left;
}

.wrench-pass {
  color: #527b62;
  font-weight: 600;
}

.wrench-warning {
  color: #a47a45;
  font-weight: 600;
}

/* ===== EQUATIONS ===== */

.wrench-equation {
  max-width: 750px;
  margin: 18px auto;
  padding: 10px;
  font-family: Georgia, serif;
  font-size: 21px;
  line-height: 1.8;
  background: transparent;
  overflow-x: auto;
}

.wrench-equation-label {
  display: block;
  font-family: Arial, sans-serif;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1.3px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 8px;
}

.wrench-equation-result {
  display: block;
  font-size: 17px;
  color: #526d60;
  margin-top: 5px;
}

/* ===== CALCULATION GROUPS ===== */

.wrench-calculations {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  max-width: 800px;
  margin: 25px auto;
}

.wrench-calculation {
  padding: 18px 12px;
  border-bottom: 1px solid #ddd;
}

.wrench-calculation .wrench-equation {
  margin: 0;
  padding: 0;
  font-size: 19px;
}

/* ===== LINKS ===== */

.wrench-link {
  display: inline-block;
  margin: 10px 5px;
  padding: 10px 22px;
  border: 1px solid #999;
  border-radius: 5px;
  color: #444;
  font-size: 14px;
  text-decoration: none;
  transition: 0.2s ease;
}

.wrench-link:hover {
  background: #e5e9e6;
  color: #222;
  text-decoration: none;
}

/* ===== MATLAB APPENDIX ===== */

.wrench-appendix {
  max-width: 800px;
  margin: 24px auto;
  text-align: left;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.wrench-appendix summary {
  padding: 18px 0;
  cursor: pointer;
  font-size: 15px;
  font-weight: 600;
  color: #444;
}

.wrench-appendix pre {
  background: transparent !important;
  border: none;
  padding: 16px 0;
  font-size: 12px;
  line-height: 1.7;
  overflow-x: auto;
  color: #444;
  text-align: left;
}

.wrench-appendix code {
  background: transparent !important;
  color: inherit;
}

/* ===== MOBILE ===== */

@media (max-width: 700px) {

  .wrench-page {
    width: calc(100% - 36px);
  }

  .wrench-meta {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 18px;
  }

  .wrench-meta-value {
    font-size: 12px;
  }

  .wrench-gallery {
    grid-template-columns: 1fr;
  }

  .wrench-gallery img {
    height: auto;
    max-height: 340px;
  }

  .wrench-stats {
    gap: 10px;
  }

  .wrench-stat-value {
    font-size: 25px;
  }

  .wrench-stat-label {
    font-size: 11px;
  }

  .wrench-table {
    font-size: 12px;
  }

  .wrench-table th,
  .wrench-table td {
    padding: 11px 7px;
  }

  .wrench-calculations {
    grid-template-columns: 1fr;
    gap: 8px;
  }

  .wrench-equation {
    font-size: 18px;
  }

}

</style>

<div class="wrench-page">

<!-- ===== PROJECT OVERVIEW ===== -->

<section>

  <h1>Torque Wrench Design & Structural Analysis</h1>

  <div class="wrench-meta">

    <div>
      <span class="wrench-meta-label">Course</span>
      <span class="wrench-meta-value">MAE 3270 — Materials</span>
    </div>

    <div>
      <span class="wrench-meta-label">Focus</span>
      <span class="wrench-meta-value">Mechanical Design & FEA</span>
    </div>

    <div>
      <span class="wrench-meta-label">Year</span>
      <span class="wrench-meta-value">Fall 2026</span>
    </div>

    <div>
      <span class="wrench-meta-label">Group Members</span>
      <span class="wrench-meta-value">
        Jenny Wu, Azra Ozgen, Anya Besana
      </span>
    </div>

  </div>

  <h2>Project Overview</h2>

  <p>
    This project focused on redesigning a horizontally
    indicating torque wrench to improve its mechanical
    performance under a maximum applied torque of
    600 in·lbf.
  </p>

  <p>
    We combined material selection, analytical calculations,
    CAD modeling and finite element analysis to investigate
    how geometry and material properties influence strength,
    deflection, fracture resistance and fatigue performance.
    Our goal was to develop a wrench that provides sufficient
    deflection for the torque indicator while maintaining
    adequate structural safety factors.
  </p>

  <figure class="wrench-hero">
    <img src="{{ '/assets/images/wrench-cad.png' | relative_url }}"
         alt="Redesigned torque wrench CAD model">
    <figcaption>
      Figure 1. CAD model of the redesigned torque wrench.
    </figcaption>
  </figure>

  <div class="wrench-stats">

    <div class="wrench-stat">
      <span class="wrench-stat-value">600</span>
      <span class="wrench-stat-label">
        Design Torque (in·lbf)
      </span>
    </div>

    <div class="wrench-stat">
      <span class="wrench-stat-value">1.37</span>
      <span class="wrench-stat-label">
        Estimated Handle Weight (lb)
      </span>
    </div>

    <div class="wrench-stat">
      <span class="wrench-stat-value">$9.48</span>
      <span class="wrench-stat-label">
        Estimated Material Cost
      </span>
    </div>

  </div>

</section>

<!-- ===== DESIGN REQUIREMENTS ===== -->

<section>

  <h2>Design Requirements</h2>

  <p>
    The wrench needed to withstand the specified torque
    while providing enough deflection for the user to
    read the torque indicator. The design also needed
    to resist mechanical failure and crack growth
    under repeated loading.
  </p>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Design Criterion</th>
          <th>Requirement</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td>Maximum applied torque</td>
          <td>600 in·lbf</td>
        </tr>

        <tr>
          <td>Load point deflection</td>
          <td>≥ 1.00 in</td>
        </tr>

        <tr>
          <td>Strength safety factor</td>
          <td>≥ 2.00</td>
        </tr>

        <tr>
          <td>Crack growth safety factor</td>
          <td>≥ 2.00</td>
        </tr>

        <tr>
          <td>Fatigue safety factor</td>
          <td>≥ 1.50</td>
        </tr>

        <tr>
          <td>Assumed crack depth</td>
          <td>0.04 in</td>
        </tr>

        <tr>
          <td>Fatigue life reference</td>
          <td>100,000 cycles</td>
        </tr>
      </tbody>

    </table>

  </div>

  <p>
    Additional considerations included material cost,
    weight, machinability, recyclability and susceptibility
    to stress corrosion cracking. These factors helped
    guide our material and geometry decisions.
  </p>

</section>

<!-- ===== BASELINE DESIGN ===== -->

<section>

  <h2>Baseline Design Analysis</h2>

  <p>
    We first evaluated the original M42 steel wrench
    using analytical beam calculations and ANSYS.
    The baseline analysis helped identify the limitations
    of the original design and establish the main
    objectives for our redesign.
  </p>

  <figure class="wrench-hero" style="max-width: 380px;">
    <img src="{{ '/assets/images/wrench-drive-sketch.png' | relative_url }}"
        alt="Original torque wrench drive geometry sketch">
    <figcaption>
      Figure 2. Original drive geometry and dimensions.
    </figcaption>
  </figure>

  <h3>Baseline Geometry & Material Properties</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Parameter</th>
          <th>Baseline Value</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td>Material</td>
          <td>M42 Steel</td>
        </tr>

        <tr>
          <td>Handle length</td>
          <td>16 in</td>
        </tr>

        <tr>
          <td>Handle width (bending direction)</td>
          <td>0.45 in</td>
        </tr>

        <tr>
          <td>Handle thickness</td>
          <td>0.50 in</td>
        </tr>

        <tr>
          <td>Young's modulus</td>
          <td>32,000 ksi</td>
        </tr>

        <tr>
          <td>Poisson's ratio</td>
          <td>0.29</td>
        </tr>

        <tr>
          <td>Tensile strength</td>
          <td>370 ksi</td>
        </tr>

        <tr>
          <td>Fracture toughness</td>
          <td>15 ksi·√in</td>
        </tr>

        <tr>
          <td>Fatigue strength (10<sup>5</sup> cycles)</td>
          <td>150 ksi</td>
        </tr>

        <tr>
          <td>Density</td>
          <td>0.29 lb/in³</td>
        </tr>

        <tr>
          <td>Material cost per pound</td>
          <td>$6.00</td>
        </tr>
      </tbody>

    </table>

  </div>

  <h3>Analytical Assumptions</h3>

  <p>
    The wrench handle was modeled as a cantilever beam
    with a uniform rectangular cross section. The material
    was assumed to be homogeneous and linearly elastic.
    A transverse force was applied perpendicular to the
    handle to produce a maximum torque of 600 in·lbf.
  </p>

  <p>
    The analytical model neglected localized stress
    concentrations at the drive-to-handle connection.
    An initial crack depth of 0.04 in and a crack geometry
    factor of 1.12 were assumed. Fatigue strength was
    estimated using material data at 100,000 cycles
    under fully reversed loading (R = −1).
  </p>

  <figure class="wrench-hero" style="max-width: 620px;">
    <img src="{{ '/assets/images/wrench-loading-diagram.png' | relative_url }}"
        alt="Simplified torque wrench geometry and loading diagram">
    <figcaption>
      Figure 3. Simplified torque wrench model showing
      the applied force, torque, coordinate system
      and geometric dimensions.
    </figcaption>
  </figure>

  <h3>Baseline Hand Calculations</h3>

  <div class="wrench-calculations">

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Force
        </span>

        P = T / L

        <br>

        P = 600 / 16

        <span class="wrench-equation-result">
          P = 37.50 lbf
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Area Moment of Inertia
        </span>

        I = bh³ / 12

        <br>

        I = 0.50(0.45)³ / 12

        <span class="wrench-equation-result">
          I = 0.003797 in⁴
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Maximum Bending Stress
        </span>

        σ<sub>max</sub> = T(h/2) / I

        <br>

        σ<sub>max</sub> = 600(0.225) / 0.003797

        <span class="wrench-equation-result">
          σ<sub>max</sub> = 35.56 ksi
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Load Point Deflection
        </span>

        δ = PL³ / 3EI

        <br>

        δ = 37.5(16³) / [3(32 × 10⁶)(0.003797)]

        <span class="wrench-equation-result">
          δ = 0.421 in
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Stress Intensity Factor
        </span>

        K<sub>I</sub> = Yσ<sub>max</sub>√(πa)

        <br>

        K<sub>I</sub> = 1.12(35.56)√[π(0.04)]

        <span class="wrench-equation-result">
          K<sub>I</sub> = 14.12 ksi·√in
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Strength Safety Factor
        </span>

        n<sub>strength</sub> = S<sub>u</sub> / σ<sub>max</sub>

        <br>

        n<sub>strength</sub> = 370 / 35.56

        <span class="wrench-equation-result">
          n<sub>strength</sub> = 10.40
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Crack Growth Safety Factor
        </span>

        n<sub>crack</sub> = K<sub>IC</sub> / K<sub>I</sub>

        <br>

        n<sub>crack</sub> = 15 / 14.12

        <span class="wrench-equation-result">
          n<sub>crack</sub> = 1.06
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Fatigue Safety Factor
        </span>

        n<sub>fatigue</sub> =
        S<sub>fatigue</sub> / σ<sub>max</sub>

        <br>

        n<sub>fatigue</sub> = 150 / 35.56

        <span class="wrench-equation-result">
          n<sub>fatigue</sub> = 4.22
        </span>

      </div>

    </div>

  </div>

  <h3>Weight & Material Cost</h3>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Estimated Handle Weight
    </span>

    W = ρbhL

    <br>

    W = 0.29(0.50)(0.45)(16)

    <span class="wrench-equation-result">
      W = 1.044 lb
    </span>

  </div>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Estimated Material Cost
    </span>

    C = 1.044(6.00)

    <span class="wrench-equation-result">
      C = $6.26
    </span>

  </div>

  <h3>Baseline Hand Calculation Results</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Design Criterion</th>
          <th>Required</th>
          <th>Result</th>
          <th>Status</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Load point deflection</td>
          <td>≥ 1.00 in</td>
          <td>0.421 in</td>
          <td class="wrench-warning">Fail</td>
        </tr>

        <tr>
          <td>Strength safety factor</td>
          <td>≥ 2.00</td>
          <td>10.40</td>
          <td class="wrench-pass">Pass</td>
        </tr>

        <tr>
          <td>Crack growth safety factor</td>
          <td>≥ 2.00</td>
          <td>1.06</td>
          <td class="wrench-warning">Fail</td>
        </tr>

        <tr>
          <td>Fatigue safety factor</td>
          <td>≥ 1.50</td>
          <td>4.22</td>
          <td class="wrench-pass">Pass</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    Although the original wrench had sufficient nominal
    strength and fatigue resistance, it failed the
    deflection and crack growth requirements. The redesign
    therefore needed to improve flexibility and fracture
    resistance without compromising the remaining
    safety factors.
  </p>

  <h3>Baseline Finite Element Analysis</h3>

  <p>
    The baseline wrench was evaluated in ANSYS under
    the specified torque loading. The FEM model included
    the drive geometry and its connection to the handle.
    Normal stress and total deformation were evaluated
    to compare the numerical results with the analytical
    beam predictions.
  </p>

  <div class="wrench-gallery">

    <figure>
      <img src="{{ '/assets/images/wrench-baseline-stress.png' | relative_url }}"
           alt="Baseline normal stress contour">
      <figcaption>
        Figure 4. Normal stress distribution of the
        baseline design.
      </figcaption>
    </figure>

    <figure>
      <img src="{{ '/assets/images/wrench-baseline-deflection.png' | relative_url }}"
           alt="Baseline deformation contour">
      <figcaption>
        Figure 5. Total deformation of the baseline design.
      </figcaption>
    </figure>

  </div>

  <h3>Comparison of Hand Calculations & FEM</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Parameter</th>
          <th>Analytical</th>
          <th>FEM</th>
          <th>Difference</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Maximum normal stress</td>
          <td>35.56 ksi</td>
          <td>96.156 ksi</td>
          <td>+170.4%</td>
        </tr>

        <tr>
          <td>Load point deflection</td>
          <td>0.421 in</td>
          <td>0.4667 in</td>
          <td>+10.9%</td>
        </tr>

      </tbody>

    </table>

  </div>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Percentage Difference Relative to Analytical Prediction
    </span>

    Difference = (FEM − Analytical) / Analytical × 100%

  </div>

  <p>
    The FEM analysis predicted a maximum normal stress
    that was approximately 170.4% higher than the
    analytical result. The highest stress occurred
    where the drive meets the handle.
  </p>

  <p>
    The analytical model assumed that the handle was
    directly clamped and had a uniform cross section.
    The FEM model instead constrained the drive and
    included the geometry of the connection. This
    allowed the simulation to capture localized stress
    concentrations that were not represented by the
    simplified beam equations.
  </p>

  <p>
    The FEM deflection was approximately 10.9% higher
    than the analytical prediction. This difference
    is likely associated with the different boundary
    conditions and additional geometry included in
    the FEM model. Both methods confirmed that the
    baseline wrench did not provide sufficient
    deflection for the torque indicator.
  </p>

</section>

<!-- ===== MATERIAL SELECTION ===== -->

<section>

  <h2>Material Selection</h2>

  <p>
    Using the Granta materials database, we explored
    different materials and handle dimensions to balance
    mechanical performance with cost and usability.
    Fracture toughness was particularly important because
    the original M42 steel wrench failed the crack
    growth requirement.
  </p>

  <p>
    We selected a cast 50Cr–50Ni chromium-nickel alloy
    primarily because of its high fracture toughness.
    Its fracture toughness of 123 ksi·√in is 8.2 times
    greater than that of the original M42 steel.
  </p>

  <p>
    Although the selected alloy has lower tensile and
    fatigue strengths, its improved fracture toughness
    allows the redesigned wrench to satisfy the
    analytical crack growth requirement. Its slightly
    lower Young's modulus also contributes to greater
    flexibility.
  </p>

  <h3>Selected Material Properties</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Material Property</th>
          <th>50Cr–50Ni Alloy</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Young's modulus</td>
          <td>29,000 ksi</td>
        </tr>

        <tr>
          <td>Poisson's ratio</td>
          <td>0.26</td>
        </tr>

        <tr>
          <td>Tensile strength</td>
          <td>92 ksi</td>
        </tr>

        <tr>
          <td>Fracture toughness</td>
          <td>123 ksi·√in</td>
        </tr>

        <tr>
          <td>Fatigue strength (10<sup>5</sup> cycles)</td>
          <td>60 ksi</td>
        </tr>

        <tr>
          <td>Density</td>
          <td>0.286 lb/in³</td>
        </tr>

        <tr>
          <td>Material cost per pound</td>
          <td>$6.90</td>
        </tr>

        <tr>
          <td>Recyclability</td>
          <td>Yes</td>
        </tr>

        <tr>
          <td>Machinability</td>
          <td>Fair to moderate</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    The selected alloy is recyclable and has fair to
    moderate machinability. Although its material cost
    is higher than that of the baseline material,
    its fracture toughness made it a promising choice
    for improving the analytical performance of the wrench.
  </p>

  <p>
    Corrosion behavior would require further consideration
    before manufacturing. Recyclability and fracture
    toughness alone do not establish resistance to
    stress corrosion cracking under actual service conditions.
  </p>

</section>

<!-- ===== ANALYTICAL MODELING ===== -->

<section>

  <h2>Analytical Modeling & Design Iteration</h2>

  <p>
    We developed a MATLAB script to evaluate different
    combinations of material properties and wrench
    dimensions. The handle was modeled as a cantilever
    beam subjected to a transverse force.
  </p>

  <p>
    The script allowed us to quickly evaluate the
    effects of handle length and cross-sectional dimensions
    on stress, deflection, fracture resistance, fatigue
    safety factors, weight and material cost.
  </p>

  <h3>Governing Equations</h3>

  <div class="wrench-calculations">

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Force
        </span>

        P = T / L

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Area Moment of Inertia
        </span>

        I = bh³ / 12

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Maximum Bending Stress
        </span>

        σ<sub>max</sub> = T(h/2) / I

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Load Point Deflection
        </span>

        δ = PL³ / 3EI

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Stress Intensity Factor
        </span>

        K<sub>I</sub> = Yσ<sub>max</sub>√(πa)

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Strength Safety Factor
        </span>

        n<sub>strength</sub> =
        S<sub>u</sub> / σ<sub>max</sub>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Crack Growth Safety Factor
        </span>

        n<sub>crack</sub> = K<sub>IC</sub> / K<sub>I</sub>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Fatigue Safety Factor
        </span>

        n<sub>fatigue</sub> =
        S<sub>fatigue</sub> / σ<sub>max</sub>

      </div>

    </div>

  </div>

  <p>
    In these equations, T is the applied torque and L
    is the distance from the drive to the applied load.
    The dimension h represents the cross-sectional
    dimension in the bending direction while b represents
    the perpendicular dimension. E is Young's modulus
    and I is the area moment of inertia.
  </p>

  <p>
    The crack geometry factor Y was assumed to be 1.12
    and the initial crack depth a was 0.04 in. The
    strength safety factor was based on tensile strength.
    The fatigue safety factor used fully reversed
    fatigue strength at 100,000 cycles as a simplified
    design estimate.
  </p>

  <h3>Geometry Optimization</h3>

  <p>
    Increasing the handle length was the primary
    geometric change. Substituting the applied force
    equation into the deflection equation shows that
    deflection increases with the square of the handle
    length when torque is held constant.
  </p>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Deflection Under Constant Applied Torque
    </span>

    δ = TL² / 3EI

  </div>

  <p>
    Increasing the handle length therefore allowed us
    to improve deflection without increasing the
    nominal bending moment at the fixed end.
  </p>

  <p>
    We also reduced the handle width from 0.45 to
    0.42 in and increased the thickness from 0.50
    to 0.52 in. These changes reduced the area moment
    of inertia from approximately 0.003797 to
    0.003210 in⁴ and increased the flexibility
    of the handle.
  </p>

  <p>
    However, reducing the area moment of inertia also
    increases bending stress. The final dimensions
    were selected to balance the minimum deflection
    requirement with the analytical strength and
    fatigue safety factor requirements.
  </p>

  <h3>Redesigned Wrench Hand Calculations</h3>

  <div class="wrench-calculations">

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Force
        </span>

        P = 600 / 22

        <span class="wrench-equation-result">
          P = 27.27 lbf
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Area Moment of Inertia
        </span>

        I = 0.52(0.42)³ / 12

        <span class="wrench-equation-result">
          I = 0.003210 in⁴
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Maximum Bending Stress
        </span>

        σ<sub>max</sub> = 600(0.21) / 0.003210

        <span class="wrench-equation-result">
          σ<sub>max</sub> = 39.25 ksi
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Load Point Deflection
        </span>

        δ = 27.27(22³) / [3(29 × 10⁶)(0.003210)]

        <span class="wrench-equation-result">
          δ = 1.040 in
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Applied Stress Intensity Factor
        </span>

        K<sub>I</sub> = 1.12(39.25)√[π(0.04)]

        <span class="wrench-equation-result">
          K<sub>I</sub> = 15.58 ksi·√in
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Strength Safety Factor
        </span>

        n<sub>strength</sub> = 92 / 39.25

        <span class="wrench-equation-result">
          n<sub>strength</sub> = 2.34
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Crack Growth Safety Factor
        </span>

        n<sub>crack</sub> = 123 / 15.58

        <span class="wrench-equation-result">
          n<sub>crack</sub> = 7.89
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Fatigue Safety Factor
        </span>

        n<sub>fatigue</sub> = 60 / 39.25

        <span class="wrench-equation-result">
          n<sub>fatigue</sub> = 1.53
        </span>

      </div>

    </div>

  </div>

  <h3>Weight & Material Cost</h3>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Estimated Handle Weight
    </span>

    W = ρbhL

    <br>

    W = 0.286(0.52)(0.42)(22)

    <span class="wrench-equation-result">
      W = 1.374 lb
    </span>

  </div>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Estimated Material Cost
    </span>

    C = W × Cost per Pound

    <br>

    C = 1.374(6.90)

    <span class="wrench-equation-result">
      C = $9.48
    </span>

  </div>

  <h3>Analytical Requirement Verification</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Design Criterion</th>
          <th>Required</th>
          <th>Analytical Result</th>
          <th>Status</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Load point deflection</td>
          <td>≥ 1.00 in</td>
          <td>1.040 in</td>
          <td class="wrench-pass">Pass</td>
        </tr>

        <tr>
          <td>Strength safety factor</td>
          <td>≥ 2.00</td>
          <td>2.34</td>
          <td class="wrench-pass">Pass</td>
        </tr>

        <tr>
          <td>Crack growth safety factor</td>
          <td>≥ 2.00</td>
          <td>7.89</td>
          <td class="wrench-pass">Pass</td>
        </tr>

        <tr>
          <td>Fatigue safety factor</td>
          <td>≥ 1.50</td>
          <td>1.53</td>
          <td class="wrench-pass">Pass</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    The selected design satisfied all four numerical
    thresholds under the simplified analytical model.
    However, the fatigue safety factor was only
    slightly above the minimum requirement. This
    made further investigation through FEM particularly
    important.
  </p>

  <h3>Baseline vs. Redesigned Wrench</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Parameter</th>
          <th>Baseline</th>
          <th>Redesign</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Material</td>
          <td>M42 Steel</td>
          <td>50Cr–50Ni Alloy</td>
        </tr>

        <tr>
          <td>Handle length</td>
          <td>16 in</td>
          <td>22 in</td>
        </tr>

        <tr>
          <td>Handle width</td>
          <td>0.45 in</td>
          <td>0.42 in</td>
        </tr>

        <tr>
          <td>Handle thickness</td>
          <td>0.50 in</td>
          <td>0.52 in</td>
        </tr>

        <tr>
          <td>Area moment of inertia</td>
          <td>0.003797 in⁴</td>
          <td>0.003210 in⁴</td>
        </tr>

        <tr>
          <td>Analytical normal stress</td>
          <td>35.56 ksi</td>
          <td>39.25 ksi</td>
        </tr>

        <tr>
          <td>Analytical deflection</td>
          <td>0.421 in</td>
          <td class="wrench-pass">1.040 in</td>
        </tr>

        <tr>
          <td>Strength safety factor</td>
          <td>10.40</td>
          <td>2.34</td>
        </tr>

        <tr>
          <td>Crack growth safety factor</td>
          <td>1.06</td>
          <td class="wrench-pass">7.89</td>
        </tr>

        <tr>
          <td>Fatigue safety factor</td>
          <td>4.22</td>
          <td>1.53</td>
        </tr>

        <tr>
          <td>Estimated handle weight</td>
          <td>1.04 lb</td>
          <td>1.37 lb</td>
        </tr>

        <tr>
          <td>Estimated material cost</td>
          <td>$6.26</td>
          <td>$9.48</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    The redesigned handle is approximately 32% heavier
    and has a 51% higher estimated material cost.
    We accepted these trade-offs to achieve the required
    deflection and significantly improve analytical
    resistance to crack growth.
  </p>

  <p>
    The redesign also reduced the nominal strength and
    fatigue safety factors. While both remained above
    their analytical requirements, their smaller margins
    highlighted the importance of evaluating the
    actual geometry through FEM.
  </p>

</section>

<!-- ===== CAD DESIGN ===== -->

<section>

  <h2>CAD Design</h2>

  <p>
    After determining the handle dimensions through
    MATLAB, we developed a three-dimensional model
    in Fusion 360. The rectangular cross section was
    selected to balance bending stiffness with a
    manageable handle size.
  </p>

  <div class="wrench-gallery">

    <figure>
      <img src="{{ '/assets/images/wrench-cad.png' | relative_url }}"
           alt="Fusion 360 torque wrench model">
      <figcaption>
        Figure 6. Redesigned torque wrench in Fusion 360.
      </figcaption>
    </figure>

    <figure>
      <img src="{{ '/assets/images/wrench-cad-drawing.png' | relative_url }}"
           alt="Dimensioned engineering drawing">
      <figcaption>
        Figure 7. Dimensioned engineering drawing
        of the redesigned wrench.
      </figcaption>
    </figure>

  </div>

  <h3>Final CAD Dimensions</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Dimension</th>
          <th>Inches</th>
          <th>Millimeters</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Nominal handle length</td>
          <td>22.00 in</td>
          <td>558.80 mm</td>
        </tr>

        <tr>
          <td>Overall model length</td>
          <td>22.25 in</td>
          <td>565.15 mm</td>
        </tr>

        <tr>
          <td>Handle width</td>
          <td>0.42 in</td>
          <td>10.67 mm</td>
        </tr>

        <tr>
          <td>Handle thickness</td>
          <td>0.52 in</td>
          <td>13.21 mm</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    The handle has a uniform rectangular cross section
    measuring 0.42 in by 0.52 in. The nominal handle
    length is 22 in while the overall CAD model
    length is 22.25 in to account for the additional
    drive geometry.
  </p>

  <p>
    The rectangular cross section provides controlled
    bending under the applied load while maintaining
    a relatively simple geometry for manufacturing.
    The drive geometry was included in the CAD model
    so that the connection could be evaluated through
    finite element analysis.
  </p>

  <p>
    The CAD model represents the primary load-bearing
    structure used for the structural analysis.
    Additional features such as the grip and torque
    indicator would require further development for
    a fully manufactured product.
  </p>

  <a class="wrench-link"
     href="https://a360.co/4ty0Vdj"
     target="_blank"
     rel="noopener noreferrer">
    View CAD Model
  </a>

</section>

<!-- ===== FINITE ELEMENT ANALYSIS ===== -->

<section>

  <h2>Finite Element Analysis</h2>

  <p>
    The redesigned CAD model was imported into ANSYS
    to evaluate the structural response of the wrench
    under the specified loading conditions. The
    simulation was used to determine whether the
    simplified analytical predictions remained valid
    when the actual drive and handle geometry were
    included.
  </p>

  <h3>Material Assignment & Model Setup</h3>

  <p>
    The redesigned wrench was modeled using the
    elastic properties of the selected 50Cr–50Ni
    chromium-nickel alloy. The Young's modulus was
    29,000 ksi and the Poisson's ratio was 0.26.
    A static structural analysis was used to evaluate
    deformation and normal stress under the maximum
    applied torque.
  </p>

  <h3>Loads & Boundary Conditions</h3>

  <p>
    The drive faces were constrained to zero displacement
    to represent the wrench engaging a fixed fastener.
    A transverse force was applied to the end face
    of the handle.
  </p>

  <p>
    The FEM loading used a nominal moment arm of
    22.25 in rather than the simplified analytical
    handle length of 22 in. The applied force was
    adjusted to maintain the same target torque.
  </p>

  <div class="wrench-equation">

    <span class="wrench-equation-label">
      Applied FEM Force
    </span>

    P = T / L

    <br>

    P = 600 / 22.25

    <span class="wrench-equation-result">
      P = 26.97 lbf
    </span>

  </div>

  <figure class="wrench-hero">

    <img src="{{ '/assets/images/wrench-boundary.png' | relative_url }}"
         alt="Applied ANSYS loads and boundary conditions">

    <figcaption>
      Figure 8. Applied force and displacement
      constraints in ANSYS.
    </figcaption>

  </figure>

  <h3>Stress & Deformation Results</h3>

  <div class="wrench-gallery">

    <figure>

      <img src="{{ '/assets/images/wrench-stress.png' | relative_url }}"
           alt="Redesigned wrench normal stress distribution">

      <figcaption>
        Figure 9. Normal stress distribution of the
        redesigned wrench.
      </figcaption>

    </figure>

    <figure>

      <img src="{{ '/assets/images/wrench-deflection.png' | relative_url }}"
           alt="Redesigned wrench total deformation">

      <figcaption>
        Figure 10. Total deformation of the redesigned
        wrench at maximum torque.
      </figcaption>

    </figure>

  </div>

  <h3>Comparison of Analytical & FEM Predictions</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Parameter</th>
          <th>Analytical</th>
          <th>FEM</th>
          <th>Difference</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Maximum normal stress</td>
          <td>39.25 ksi</td>
          <td class="wrench-warning">82.072 ksi</td>
          <td>+109.1%</td>
        </tr>

        <tr>
          <td>Load point deflection</td>
          <td>1.040 in</td>
          <td class="wrench-pass">1.1336 in</td>
          <td>+9.0%</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    The FEM deflection was 1.1336 in compared to
    the analytical prediction of 1.040 in. This
    represents a 9.0% increase. Both methods predicted
    sufficient deflection to satisfy the minimum
    requirement of 1 inch.
  </p>

  <p>
    However, the maximum FEM normal stress was
    82.072 ksi compared to the analytical prediction
    of 39.25 ksi. This represents a 109.1% increase.
    The difference is primarily attributed to the
    localized stress concentration at the drive-to-handle
    connection and the different boundary conditions.
  </p>

  <p>
    The analytical model was useful for predicting
    the overall bending behavior of the handle.
    However, it was unable to capture the local
    stress distribution near the connection.
    This demonstrates why analytical calculations
    and FEM are both important during the design process.
  </p>

  <h3>Local Strength, Fracture & Fatigue Estimates</h3>

  <p>
    To investigate the significance of the localized
    stress concentration, we applied the same simplified
    strength and fatigue safety factor equations
    using the maximum FEM normal stress.
  </p>

  <div class="wrench-calculations">

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Local Strength Safety Factor Estimate
        </span>

        n<sub>strength</sub> = 92 / 82.072

        <span class="wrench-equation-result wrench-warning"
              style="color: #a47a45;">
          n<sub>strength</sub> = 1.12
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Local Fatigue Safety Factor Estimate
        </span>

        n<sub>fatigue</sub> = 60 / 82.072

        <span class="wrench-equation-result wrench-warning"
              style="color: #a47a45;">
          n<sub>fatigue</sub> = 0.73
        </span>

      </div>

    </div>

  </div>
    <div class="wrench-equation">

    <span class="wrench-equation-label">
      Preliminary Local Fracture Safety Factor
    </span>

    K<sub>I</sub> = 1.12(82.072)√[π(0.04)]

    <br>

    K<sub>I</sub> ≈ 32.59 ksi·√in

    <br>

    n<sub>crack</sub> = 123 / 32.59

    <span class="wrench-equation-result">
      n<sub>crack</sub> ≈ 3.77
    </span>

  </div>

  <p>
    Applying the assumed crack geometry factor and crack
    depth to the maximum FEM normal stress produces a
    preliminary fracture safety factor of approximately
    3.77. This exceeds the required minimum of 2.00.
    However, a dedicated fracture mechanics analysis
    would be necessary to verify the actual crack behavior
    at the drive-to-handle connection.
  </p>

  <p>
    These estimates indicate that the localized stress
    may compromise the strength and fatigue performance
    of the wrench. They are preliminary screening
    calculations rather than a complete multiaxial
    strength or fatigue analysis.
  </p>

  <h3>Final Design Requirement Verification</h3>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>Criterion</th>
          <th>Required</th>
          <th>Analytical</th>
          <th>FEM-Based Evaluation</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Deflection</td>
          <td>≥ 1.00 in</td>
          <td class="wrench-pass">1.040 in</td>
          <td class="wrench-pass">1.1336 in</td>
        </tr>

        <tr>
          <td>Strength safety factor</td>
          <td>≥ 2.00</td>
          <td class="wrench-pass">2.34</td>
          <td class="wrench-warning">1.12 — Below target</td>
        </tr>

        <tr>
          <td>Crack growth safety factor</td>
          <td>≥ 2.00</td>
          <td class="wrench-pass">7.89</td>
          <td class="wrench-pass">3.77 — Preliminary estimate</td>
        </tr>

        <tr>
          <td>Fatigue safety factor</td>
          <td>≥ 1.50</td>
          <td class="wrench-pass">1.53</td>
          <td class="wrench-warning">0.73 — Below target</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    Although the hand calculations satisfied all four
    numerical design requirements, the FEM analysis
    revealed a significant stress concentration at
    the drive-to-handle connection.
  </p>

  <p>
    The deflection requirement was satisfied by both
    methods. However, the local strength and fatigue
    estimates were below their required minimum values.
    A separate fracture mechanics analysis would also
    be needed to verify crack growth resistance at
    the connection.
  </p>

  <h3>Model Limitations</h3>

  <p>
    The FEM analysis evaluated the elastic structural
    response under a static load. It did not directly
    simulate fatigue crack initiation, crack propagation
    or permanent deformation.
  </p>

  <p>
    The maximum stress near the constrained connection
    may also be sensitive to mesh size and boundary
    conditions. A mesh convergence study would be
    necessary to determine whether the reported peak
    stress is representative of the physical geometry
    or influenced by numerical stress concentrations.
  </p>

</section>

<!-- ===== DESIGN RESULTS ===== -->

<section>

  <h2>Design Results</h2>

  <div class="wrench-stats">

    <div class="wrench-stat">

      <span class="wrench-stat-value">143%</span>

      <span class="wrench-stat-label">
        Increase in FEM Deflection
      </span>

    </div>

    <div class="wrench-stat">

      <span class="wrench-stat-value">14.6%</span>

      <span class="wrench-stat-label">
        Reduction in FEM Peak Stress
      </span>

    </div>

    <div class="wrench-stat">

      <span class="wrench-stat-value">7.89</span>

      <span class="wrench-stat-label">
        Analytical Fracture Safety Factor
      </span>

    </div>

  </div>

  <div class="wrench-table-wrap">

    <table class="wrench-table">

      <thead>
        <tr>
          <th>FEM Result</th>
          <th>Baseline</th>
          <th>Redesign</th>
          <th>Change</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Maximum normal stress</td>
          <td>96.156 ksi</td>
          <td>82.072 ksi</td>
          <td class="wrench-pass">−14.6%</td>
        </tr>

        <tr>
          <td>Total deformation</td>
          <td>0.4667 in</td>
          <td>1.1336 in</td>
          <td class="wrench-pass">+143%</td>
        </tr>

      </tbody>

    </table>

  </div>

  <p>
    Compared to the baseline design, the redesigned
    wrench achieved greater deflection and lower
    maximum normal stress in the FEM simulations.
    The selected material also provided substantially
    improved analytical resistance to crack growth.
  </p>

  <p>
    The redesign successfully addressed the original
    deflection limitation and satisfied all four
    requirements under the simplified analytical
    model. However, the localized FEM stress indicated
    that further geometric refinement was necessary
    before the wrench could be considered ready for
    manufacturing or physical use.
  </p>

  <h3>Future Design Improvements</h3>

  <p>
    A potential improvement would be to introduce
    a smoother transition or fillet between the
    drive and handle. This could reduce the localized
    stress concentration without significantly changing
    the flexibility of the rest of the handle.
  </p>

  <p>
    Using the selected material properties and the
    required strength and fatigue safety factors,
    we determined the following allowable stress
    targets under our simplified analytical assumptions.
  </p>

  <div class="wrench-calculations">

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Strength-Based Allowable Stress
        </span>

        σ<sub>allow</sub> = 92 / 2

        <span class="wrench-equation-result">
          σ<sub>allow</sub> = 46 ksi
        </span>

      </div>

    </div>

    <div class="wrench-calculation">

      <div class="wrench-equation">

        <span class="wrench-equation-label">
          Fatigue-Based Allowable Stress
        </span>

        σ<sub>allow</sub> = 60 / 1.5

        <span class="wrench-equation-result">
          σ<sub>allow</sub> = 40 ksi
        </span>

      </div>

    </div>

  </div>

  <p>
    The fatigue requirement governs the simplified
    allowable stress target. The maximum normal stress
    would therefore need to be reduced to approximately
    40 ksi or less to satisfy both the strength and
    fatigue screening requirements.
  </p>

  <p>
    Further FEM analysis with mesh refinement around
    the connection would be necessary to evaluate
    the effectiveness of a fillet or other geometric
    modification. Physical testing would also be
    required to verify the wrench's structural safety
    and torque measurement accuracy.
  </p>

</section>

<!-- ===== ENGINEERING REFLECTION ===== -->

<section>

  <h2>Engineering Reflection</h2>

  <h3>1. Manufacturing & Commercial Considerations</h3>

  <p>
    If we were going to manufacture and sell this
    wrench, we would want to think beyond whether
    it simply meets the numerical requirements.
    We would consider how comfortable it is to hold
    and how easy it is to use. Smoother transitions
    could improve both its appearance and structural
    performance.
  </p>

  <p>
    Although our estimated material cost is only $9.48,
    machining and assembly would also contribute to
    the final selling price. We would need to find
    a balance between making the wrench affordable
    and ensuring that it is durable enough to last.
  </p>

  <p>
    We would also consider the environmental benefits
    of designing a product that does not need to be
    replaced frequently. Additional safety testing
    would help us understand how the wrench performs
    after repeated use or accidental drops.
  </p>

  <h3>2. Additional Knowledge & Skills</h3>

  <p>
    We would need to learn more about taking a design
    from a CAD model to an actual manufactured product.
    Our calculations and simulations provide a good
    starting point but do not account for every
    manufacturing limitation.
  </p>

  <p>
    We would want to better understand machining
    processes and how manufacturing tolerances affect
    the final product. We would also need to learn
    how to properly calibrate and physically test
    the wrench to ensure that it is accurate and
    safe to use.
  </p>

  <p>
    This project also showed us that we could benefit
    from a deeper understanding of finite element
    analysis. Learning how to select appropriate
    boundary conditions and evaluate mesh convergence
    would help us become more confident in the
    results of our simulations.
  </p>

  <h3>3. Acquiring Engineering Knowledge</h3>

  <p>
    We would reach out to engineers and machinists
    who have experience designing and manufacturing
    similar products. Some of the most valuable
    things we have learned through our engineering
    projects have come from working with others
    and building things ourselves.
  </p>

  <p>
    We would also look through technical literature
    and industry standards to strengthen our understanding.
    Physically building and testing prototypes would
    be especially valuable because it would expose
    us to problems that we might not encounter
    through simulations alone.
  </p>

  <p>
    We think there is a lot of value in combining
    what we learn in the classroom with the experience
    of people who have worked on similar problems
    in the real world.
  </p>

  <h3>4. Lifelong Learning in Engineering</h3>

  <p>
    One of our favorite parts of engineering is that
    there is always something new to learn. We often
    go into a project thinking we have a good
    understanding of how something will work only
    to discover something we had never considered.
  </p>

  <p>
    This project was a good example of that because
    our FEM results revealed limitations in our
    hand calculations. It was interesting to see
    how a design that appeared successful analytically
    could still have issues when we considered
    its actual geometry.
  </p>

  <p>
    Throughout our careers we want to challenge
    ourselves by taking on unfamiliar projects and
    learning from the people around us. We never
    want to become so comfortable with what we
    already know that we stop looking for ways
    to improve.
  </p>

</section>

<!-- ===== MATLAB APPENDIX ===== -->

<section>

  <h2>MATLAB Appendix</h2>

  <p>
    The following MATLAB script consolidates the
    analytical calculations for the baseline and
    redesigned wrench. It evaluates bending stress,
    deflection, fracture resistance, fatigue safety
    factors, estimated handle weight and material cost.
  </p>

  <details class="wrench-appendix">

    <summary>View MATLAB Calculation Code</summary>

<pre><code>% MAE 3270 - Torque Wrench Design
% Analytical calculations for baseline and redesign

clear;
clc;

% Common inputs

M = 600;        % Maximum torque (in-lbf)
a = 0.04;       % Assumed crack depth (in)
Y = 1.12;       % Crack geometry factor

% Material names

names = {
    'M42 Steel'
    'Chromium-Nickel Alloy, 50Cr-50Ni, as cast'
};

% Geometry
% First value = baseline
% Second value = redesign

L = [16, 22];       % Handle length (in)
h = [0.45, 0.42];   % Width in bending direction (in)
b = [0.50, 0.52];   % Thickness (in)

% Material properties

E = [32e6, 29e6];          % Young's modulus (psi)
nu = [0.29, 0.26];         % Poisson's ratio
su = [370e3, 92e3];        % Tensile strength (psi)
KIC = [15e3, 123e3];       % Fracture toughness
                           % (psi sqrt(in))

sfatigue = [150e3, 60e3];  % Fatigue strength (psi)
                           % 10^5 cycles, R = -1

rho = [0.29, 0.286];       % Density (lb/in^3)
cost = [6.00, 6.90];       % Material cost ($/lb)

% Evaluate both designs

for i = 1:2

    % Area moment of inertia (in^4)

    I = b(i)*h(i)^3/12;

    % Applied transverse force (lbf)

    P = M/L(i);

    % Load point deflection (in)

    delta = (P*L(i)^3)/(3*E(i)*I);

    % Maximum normal stress (psi)

    s_max = M*(h(i)/2)/I;

    % Applied stress intensity factor

    K_applied = Y*s_max*sqrt(pi*a);

    % Safety factors

    x_strength = su(i)/s_max;
    x_crack = KIC(i)/K_applied;
    x_fatigue = sfatigue(i)/s_max;

    % Estimated handle weight and material cost

    weight = rho(i)*b(i)*h(i)*L(i);
    material_cost = cost(i)*weight;

    % Display results

    fprintf('\nAnalysis for %s\n', names{i});
    fprintf('-----------------------------------\n');

    fprintf('Applied force = %.2f lbf\n', P);
    fprintf('Moment of inertia = %.6f in^4\n', I);

    fprintf('Load point deflection = %.3f in', delta);

    if delta &lt; 1
        fprintf(' (FAIL)');
    else
        fprintf(' (PASS)');
    end

    fprintf('\n');

    fprintf('Maximum normal stress = %.2f ksi\n', ...
        s_max/1000);

    fprintf('Stress intensity factor = %.2f ksi sqrt(in)\n', ...
        K_applied/1000);

    fprintf('\nSafety factor results\n');

    fprintf('Strength safety factor = %.2f', ...
        x_strength);

    if x_strength &lt; 2
        fprintf(' (FAIL)');
    else
        fprintf(' (PASS)');
    end

    fprintf('\n');

    fprintf('Crack growth safety factor = %.2f', ...
        x_crack);

    if x_crack &lt; 2
        fprintf(' (FAIL)');
    else
        fprintf(' (PASS)');
    end

    fprintf('\n');

    fprintf('Fatigue safety factor = %.2f', ...
        x_fatigue);

    if x_fatigue &lt; 1.5
        fprintf(' (FAIL)');
    else
        fprintf(' (PASS)');
    end

    fprintf('\n');

    fprintf('\nEconomic factors\n');

    fprintf('Estimated handle weight = %.2f lb\n', ...
        weight);

    fprintf('Estimated material cost = $%.2f\n', ...
        material_cost);

    % Check analytical requirements

    passes = [
        delta &gt;= 1
        x_strength &gt;= 2
        x_crack &gt;= 2
        x_fatigue &gt;= 1.5
    ];

    fprintf('\nRequirements passed = %d/4\n', ...
        sum(passes));

end

% FEM comparison

baseline_stress_analytical = 35.56;
baseline_stress_FEM = 96.156;

baseline_delta_analytical = 0.421;
baseline_delta_FEM = 0.4667;

redesign_stress_analytical = 39.25;
redesign_stress_FEM = 82.072;

redesign_delta_analytical = 1.040;
redesign_delta_FEM = 1.1336;

% Percentage differences relative to analytical values

baseline_stress_difference = ...
    (baseline_stress_FEM - baseline_stress_analytical) ...
    / baseline_stress_analytical * 100;

baseline_delta_difference = ...
    (baseline_delta_FEM - baseline_delta_analytical) ...
    / baseline_delta_analytical * 100;

redesign_stress_difference = ...
    (redesign_stress_FEM - redesign_stress_analytical) ...
    / redesign_stress_analytical * 100;

redesign_delta_difference = ...
    (redesign_delta_FEM - redesign_delta_analytical) ...
    / redesign_delta_analytical * 100;

% Compare baseline and redesigned FEM results

stress_reduction = ...
    (baseline_stress_FEM - redesign_stress_FEM) ...
    / baseline_stress_FEM * 100;

deflection_increase = ...
    (redesign_delta_FEM - baseline_delta_FEM) ...
    / baseline_delta_FEM * 100;

% Preliminary local safety factor estimates

FEM_strength_SF = 92/redesign_stress_FEM;
FEM_fatigue_SF = 60/redesign_stress_FEM;

% Allowable stress targets (ksi)

allowable_strength_stress = 92/2;
allowable_fatigue_stress = 60/1.5;

governing_allowable_stress = min( ...
    allowable_strength_stress, ...
    allowable_fatigue_stress);

% Display FEM comparison results

fprintf('\nFEM Comparison\n');
fprintf('-----------------------------------\n');

fprintf('Baseline stress difference = %.1f%%\n', ...
    baseline_stress_difference);

fprintf('Baseline deflection difference = %.1f%%\n', ...
    baseline_delta_difference);

fprintf('Redesign stress difference = %.1f%%\n', ...
    redesign_stress_difference);

fprintf('Redesign deflection difference = %.1f%%\n', ...
    redesign_delta_difference);

fprintf('FEM stress reduction = %.1f%%\n', ...
    stress_reduction);

fprintf('FEM deflection increase = %.1f%%\n', ...
    deflection_increase);

fprintf('Local strength safety factor = %.2f\n', ...
    FEM_strength_SF);

fprintf('Local fatigue safety factor = %.2f\n', ...
    FEM_fatigue_SF);

fprintf('Governing allowable stress = %.2f ksi\n', ...
    governing_allowable_stress);
</code></pre>

  </details>

</section>

</div>