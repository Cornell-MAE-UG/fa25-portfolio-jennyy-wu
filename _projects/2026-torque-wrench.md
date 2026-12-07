---
layout: project
title: Torque Wrench Design & Structural Analysis
permalink: /projects/torque-wrench/
description: Mechanical Design, Material Selection & Finite Element Analysis
technologies: [Fusion 360, ANSYS, MATLAB, Granta, Material Selection, Fracture Mechanics, Fatigue Analysis]
---

<style>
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
  margin: 24px 0 12px;
}

.wrench-page p {
  max-width: 800px;
  margin: 0 auto 16px;
  font-size: 16px;
  line-height: 1.85;
  color: #444;
}

.wrench-page section {
  margin-bottom: 46px;
}

/* PROJECT INFORMATION */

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
  color: #333;
}

/* IMAGES */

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

/* RESULTS */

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
  color: #666;
}

/* TABLES */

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
}

.wrench-table th {
  font-weight: 600;
  color: #222;
  padding: 13px 10px;
  border-bottom: 2px solid #ccc;
}

.wrench-table td {
  padding: 13px 10px;
  border-bottom: 1px solid #ddd;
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

/* EQUATIONS */

.wrench-equation {
  max-width: 750px;
  margin: 20px auto;
  padding: 10px;
  font-family: Georgia, serif;
  font-size: 21px;
  line-height: 1.8;
  background: transparent;
}

.wrench-equation-label {
  display: block;
  font-family: Arial, sans-serif;
  font-size: 11px;
  letter-spacing: 1.3px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 8px;
}

/* LINKS */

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
}

@media (max-width: 700px) {
  .wrench-page {
    width: calc(100% - 36px);
  }

  .wrench-meta {
    gap: 10px;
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

  .wrench-table {
    font-size: 12px;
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
    We combined material selection, analytical stress
    calculations, CAD modeling and finite element analysis
    to evaluate the effects of geometry and material
    properties on strength, deflection, fracture resistance
    and fatigue life.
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
      <span class="wrench-stat-label">Design Torque (in·lbf)</span>
    </div>
    <div class="wrench-stat">
      <span class="wrench-stat-value">1.37</span>
      <span class="wrench-stat-label">Estimated Weight (lb)</span>
    </div>
    <div class="wrench-stat">
      <span class="wrench-stat-value">$9.48</span>
      <span class="wrench-stat-label">Estimated Material Cost</span>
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
          <td>At least 1 in</td>
        </tr>
        <tr>
          <td>Strength safety factor</td>
          <td>2.0</td>
        </tr>
        <tr>
          <td>Crack growth safety factor</td>
          <td>2.0</td>
        </tr>
        <tr>
          <td>Fatigue safety factor</td>
          <td>1.5</td>
        </tr>
        <tr>
          <td>Assumed crack depth</td>
          <td>0.04 in</td>
        </tr>
      </tbody>
    </table>
  </div>

  <p>
    Additional considerations included material cost,
    weight, machinability, recyclability and resistance
    to corrosion.
  </p>

</section>

<!-- ===== BASELINE DESIGN ===== -->

<section>

  <h2>Baseline Design Analysis</h2>

  <p>
    We first evaluated the original M42 steel wrench
    using analytical beam calculations and ANSYS.
    The baseline design did not provide sufficient
    deflection and had an inadequate safety factor
    against crack growth.
  </p>

  <div class="wrench-gallery">

    <figure>
      <img src="{{ '/assets/images/wrench-baseline-stress.png' | relative_url }}"
           alt="Baseline normal stress contour">
      <figcaption>
        Figure 2. Normal stress distribution of the baseline design.
      </figcaption>
    </figure>

    <figure>
      <img src="{{ '/assets/images/wrench-baseline-deflection.png' | relative_url }}"
           alt="Baseline deformation contour">
      <figcaption>
        Figure 3. Total deformation of the baseline design.
      </figcaption>
    </figure>

  </div>

  <div class="wrench-table-wrap">
    <table class="wrench-table">
      <thead>
        <tr>
          <th>Parameter</th>
          <th>Analytical</th>
          <th>FEM</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Maximum normal stress</td>
          <td>35.56 ksi</td>
          <td>96.156 ksi</td>
        </tr>
        <tr>
          <td>Load point deflection</td>
          <td>0.421 in</td>
          <td>0.4667 in</td>
        </tr>
      </tbody>
    </table>
  </div>

  <p>
    The FEM analysis revealed a stress concentration
    where the drive meets the handle. This feature
    was not captured by the simplified beam model,
    which assumed that the handle was directly clamped.
  </p>

</section>

<!-- ===== MATERIAL SELECTION ===== -->

<section>

  <h2>Material Selection</h2>

  <p>
    Using the Granta materials database, we explored
    different materials and handle dimensions to balance
    mechanical performance with cost and usability.
  </p>

  <p>
    We selected a cast 50Cr–50Ni chromium-nickel alloy
    because of its high fracture toughness and resistance
    to stress corrosion cracking. Although it was more
    expensive than some alternatives, it allowed for
    a relatively compact handle cross section.
  </p>

  <div class="wrench-table-wrap">
    <table class="wrench-table">
      <thead>
        <tr>
          <th>Material Property</th>
          <th>Value</th>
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

</section>

<!-- ===== ANALYTICAL MODEL ===== -->

<section>

  <h2>Analytical Modeling & Design Iteration</h2>

  <p>
    We developed a MATLAB script to evaluate different
    combinations of material properties and wrench
    dimensions. The handle was modeled as a cantilever
    beam subjected to a transverse force.
  </p>

  <div class="wrench-equation">
    <span class="wrench-equation-label">
      Applied Force
    </span>
    F = T / L
  </div>

  <div class="wrench-equation">
    <span class="wrench-equation-label">
      Area Moment of Inertia
    </span>
    I = bh³ / 12
  </div>

  <div class="wrench-equation">
    <span class="wrench-equation-label">
      Maximum Bending Stress
    </span>
    σ<sub>max</sub> = T(h/2) / I
  </div>

  <div class="wrench-equation">
    <span class="wrench-equation-label">
      Load Point Deflection
    </span>
    δ = FL³ / 3EI
  </div>

  <p>
    Fracture mechanics and fatigue calculations were
    incorporated into the script to determine the
    corresponding safety factors for each design.
  </p>

  <div class="wrench-table-wrap">
    <table class="wrench-table">
      <thead>
        <tr>
          <th>Design Criterion</th>
          <th>Required</th>
          <th>Analytical Result</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Load point deflection</td>
          <td>1.00 in</td>
          <td class="wrench-pass">1.040 in</td>
        </tr>
        <tr>
          <td>Strength safety factor</td>
          <td>2.00</td>
          <td class="wrench-pass">2.30</td>
        </tr>
        <tr>
          <td>Crack growth safety factor</td>
          <td>2.00</td>
          <td class="wrench-pass">7.89</td>
        </tr>
        <tr>
          <td>Fatigue safety factor</td>
          <td>1.50</td>
          <td class="wrench-pass">1.53</td>
        </tr>
      </tbody>
    </table>
  </div>

  <p>
    The selected design satisfied all four numerical
    thresholds under the simplified analytical model.
    However, the small fatigue margin made further
    investigation through FEM particularly important.
  </p>

</section>

<!-- ===== CAD ===== -->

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
        Figure 4. Redesigned torque wrench in Fusion 360.
      </figcaption>
    </figure>

    <figure>
      <img src="{{ '/assets/images/wrench-cad-drawing.png' | relative_url }}"
           alt="Dimensioned engineering drawing">
      <figcaption>
        Figure 5. Dimensioned engineering drawing.
      </figcaption>
    </figure>

  </div>

  <div class="wrench-table-wrap">
    <table class="wrench-table">
      <thead>
        <tr>
          <th>Dimension</th>
          <th>Value</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Handle length</td>
          <td>22 in</td>
        </tr>
        <tr>
          <td>Overall model length</td>
          <td>22.25 in</td>
        </tr>
        <tr>
          <td>Handle width</td>
          <td>0.42 in</td>
        </tr>
        <tr>
          <td>Handle thickness</td>
          <td>0.52 in</td>
        </tr>
      </tbody>
    </table>
  </div>

  <a class="wrench-link"
     href="https://a360.co/4ty0Vdj"
     target="_blank"
     rel="noopener">
    View CAD Model
  </a>

</section>

<!-- ===== FINITE ELEMENT ANALYSIS ===== -->

<section>

  <h2>Finite Element Analysis</h2>

  <p>
    The CAD model was imported into ANSYS to evaluate
    the structural response of the wrench under the
    specified loading conditions.
  </p>

  <h3>Loads & Boundary Conditions</h3>

  <p>
    The drive faces were constrained to zero displacement.
    A transverse force of 26.97 lbf was applied to the
    end face of the handle using a 22.25 in moment arm
    to produce a nominal torque of 600 in·lbf.
  </p>

  <figure class="wrench-hero">
    <img src="{{ '/assets/images/wrench-boundary.png' | relative_url }}"
         alt="Applied ANSYS loads and boundary conditions">
    <figcaption>
      Figure 6. Applied force and displacement constraints.
    </figcaption>
  </figure>

  <h3>Stress & Deformation Results</h3>

  <div class="wrench-gallery">

    <figure>
      <img src="{{ '/assets/images/wrench-stress.png' | relative_url }}"
           alt="Redesigned wrench normal stress distribution">
      <figcaption>
        Figure 7. Normal stress distribution.
      </figcaption>
    </figure>

    <figure>
      <img src="{{ '/assets/images/wrench-deflection.png' | relative_url }}"
           alt="Redesigned wrench total deformation">
      <figcaption>
        Figure 8. Total deformation at maximum torque.
      </figcaption>
    </figure>

  </div>

  <div class="wrench-table-wrap">
    <table class="wrench-table">
      <thead>
        <tr>
          <th>Parameter</th>
          <th>Analytical</th>
          <th>FEM</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Maximum normal stress</td>
          <td>39.25 ksi</td>
          <td class="wrench-warning">82.072 ksi</td>
        </tr>
        <tr>
          <td>Load point deflection</td>
          <td>1.040 in</td>
          <td>1.1336 in</td>
        </tr>
      </tbody>
    </table>
  </div>

  <p>
    The FEM deflection was approximately 9% higher
    than the analytical prediction. Both methods
    predicted sufficient deflection for the torque
    indicator.
  </p>

  <p>
    However, the FEM analysis revealed significantly
    higher localized stress at the drive-handle
    connection. This highlighted a limitation of the
    simplified beam model and identified an area
    requiring further design refinement.
  </p>

</section>

<!-- ===== RESULTS ===== -->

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

  <p>
    Compared to the baseline design, the redesigned
    wrench achieved greater deflection and lower
    maximum normal stress in the FEM simulations.
    The selected material also provided improved
    analytical resistance to crack growth.
  </p>

  <p>
    Although the analytical results were promising,
    the localized stress at the drive connection
    indicated that the design required further
    refinement before manufacturing or physical use.
  </p>

</section>

<!-- ===== REFLECTION ===== -->

<section>

  <h2>Engineering Takeaways</h2>

  <p>
    One of the most valuable parts of this project
    was seeing how differently a simplified analytical
    model and a detailed finite element model can
    represent the same mechanical system.
  </p>

  <p>
    Our hand calculations suggested that the design
    met the requirements, but the FEM results revealed
    a stress concentration that we had not fully
    accounted for. This taught me the importance of
    questioning assumptions rather than relying on
    a single set of calculations.
  </p>

  <p>
    If I were to continue developing this wrench,
    I would investigate smoother transitions between
    the drive and handle, refine the mesh around the
    connection and explore manufacturing tolerances.
    I would also want to build and physically test
    a prototype to evaluate its accuracy and safety.
  </p>

</section>

<!-- ===== FINAL REPORT ===== -->

<section>

  <h2>Final Project Report</h2>

  <p>
    The full report includes material selection,
    analytical calculations, CAD documentation,
    finite element results and MATLAB code.
  </p>

  <a class="wrench-link"
     href="{{ '/assets/images/torque-wrench-report.pdf' | relative_url }}"
     target="_blank">
    View Full Project Report
  </a>

</section>

</div>