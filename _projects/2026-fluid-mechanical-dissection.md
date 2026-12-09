---
layout: project
title: Fluid-Mechanical Dissection
permalink: /projects/fluid-mechanical-dissection/
description: MAE 3230 Fluid Mechanics — Rotary-Vane Vacuum Pump
technologies: [Fluid Mechanics, Mechanical Dissection, Vacuum Systems, Mathematical Modeling, Engineering Analysis]
---

<style>
/* ===== FLUID-MECHANICAL DISSECTION ===== */

.fluid-page {
  width: 85vw;
  max-width: 900px;
  margin-left: 50%;
  transform: translateX(-50%);
  padding: 20px 0 65px;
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
  font-size: clamp(42px, 5vw, 58px);
  line-height: 1.1;
  margin: 0 0 16px;
}

.fluid-page h2 {
  font-size: clamp(30px, 3.5vw, 39px);
  font-weight: 400;
  margin: 0 0 18px;
}

.fluid-page p {
  max-width: 800px;
  margin: 0 auto 16px;
  font-size: 16px;
  line-height: 1.85;
  color: #444;
}

.fluid-page section {
  margin-bottom: 48px;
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
  max-width: 650px;
}

.fluid-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  max-width: 800px;
  margin: 24px auto;
}

.fluid-gallery figure {
  margin: 0;
}

.fluid-page figcaption {
  margin-top: 9px;
  font-size: 12px;
  line-height: 1.6;
  color: #888;
}

/* ===== VIDEOS ===== */

.fluid-video {
  position: relative;
  width: 100%;
  max-width: 800px;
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

/* ===== PROCESS ===== */

.fluid-process {
  max-width: 800px;
  margin: 24px auto;
  text-align: left;
}

.fluid-process-item {
  display: grid;
  grid-template-columns: 42px 1fr;
  gap: 15px;
  padding: 18px 0;
  border-bottom: 1px solid #e7e7e7;
}

.fluid-process-number {
  font-size: 13px;
  font-weight: 700;
  color: #888;
}

.fluid-process-item strong {
  display: block;
  font-size: 16px;
  margin-bottom: 5px;
}

.fluid-process-item p {
  margin: 0;
  font-size: 15px;
  line-height: 1.7;
}

/* ===== ENGINEERING FINDINGS ===== */

.fluid-results {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  max-width: 800px;
  margin: 28px auto 12px;
}

.fluid-result {
  padding: 25px 15px;
  background: #f5f5f3;
  border-radius: 5px;
}

.fluid-result-value {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 38px;
  color: #222;
  margin-bottom: 8px;
}

.fluid-result-label {
  display: block;
  font-size: 14px;
  line-height: 1.6;
  color: #555;
}

.fluid-note {
  font-size: 12px !important;
  color: #888 !important;
}

/* ===== SKILLS ===== */

.fluid-skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  max-width: 800px;
  margin: 24px auto;
}

.fluid-skill {
  padding: 8px 15px;
  border: 1px solid #dededb;
  border-radius: 4px;
  font-size: 13px;
  color: #555;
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

  .fluid-gallery,
  .fluid-results {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="fluid-page">

  <!-- ===== INTRODUCTION ===== -->

  <section>
    <h1>Fluid-Mechanical Dissection</h1>

    <div class="fluid-meta">
      <div>
        <span class="fluid-meta-label">Course</span>
        <span class="fluid-meta-value">MAE 3230</span>
      </div>

      <div>
        <span class="fluid-meta-label">Focus</span>
        <span class="fluid-meta-value">Fluid Mechanics</span>
      </div>

      <div>
        <span class="fluid-meta-label">System</span>
        <span class="fluid-meta-value">Rotary-Vane Vacuum Pump</span>
      </div>
    </div>

    <p>
      As part of MAE 3230: Fluid Mechanics at Cornell
      University, my team dissected and analyzed a
      rotary-vane vacuum pump to understand how its
      internal components work together to create
      and maintain a vacuum.
    </p>

    <p>
      Our goal was to connect the mechanical design
      of the pump to fundamental fluid mechanics
      principles by examining how gas enters,
      compresses, and exits the system.
    </p>

    <figure class="fluid-hero">
      <img
        src="{{ '/assets/images/vacuum_pump_photo.png' | relative_url }}"
        alt="Rotary-vane vacuum pump"
      >
      <figcaption>
        Figure 1. Rotary-vane vacuum pump selected
        for mechanical dissection.
      </figcaption>
    </figure>
  </section>

  <!-- ===== HOW IT WORKS ===== -->

  <section>
    <h2>How a Rotary-Vane Pump Works</h2>

    <p>
      A rotary-vane vacuum pump uses a rotating,
      off-center rotor with sliding vanes to move
      air through a sealed chamber.
    </p>

    <p>
      As the rotor turns, the spaces between the
      vanes expand near the inlet, drawing air
      into the pump. These spaces then decrease
      in volume, compressing the trapped air
      and directing it toward the outlet.
    </p>

    <p>
      By continuously removing air from a connected
      system, the pump reduces its internal pressure
      and creates a vacuum.
    </p>
  </section>

  <!-- ===== INDIVIDUAL CONTRIBUTIONS ===== -->

  <section>
    <h2>My Contributions</h2>

    <p>
      While my teammates focused on other stages
      and components of the vacuum pump, I was
      responsible for analyzing the discharge stage.
      Specifically, I investigated when the exhaust
      valve opens and how compressed gas exits
      the chamber.
    </p>

    <p>
      I developed a force balance to determine the
      pressure required to open the exhaust valve
      and applied Reynolds Transport Theorem,
      Bernoulli's equation, and conservation of mass
      to develop a mathematical model of the
      discharge flow rate.
    </p>

    <p>
      I also developed diagrams and presented my
      analysis in our team's fluid mechanics video,
      explaining how valve geometry and pressure
      differences influence discharge performance.
    </p>
  </section>

  <!-- ===== FLUID MECHANICS VIDEO ===== -->

  <section>
    <h2>Fluid Mechanics Analysis</h2>

    <p>
      Our team applied fluid mechanics principles
      to analyze the different stages of the
      vacuum pump's operation. The following
      presentation combines our individual analyses
      to explain how the pump generates and
      maintains a vacuum.
    </p>

    <div class="fluid-video">
      <iframe
        src="https://www.youtube.com/embed/VFLgb_qj3Gg"
        title="Fluid Mechanics Analysis of a Rotary-Vane Vacuum Pump"
        loading="lazy"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        allowfullscreen>
      </iframe>
    </div>

    <a
      class="fluid-video-link"
      href="https://www.youtube.com/watch?v=VFLgb_qj3Gg"
      target="_blank"
      rel="noopener noreferrer">
      Watch on YouTube
    </a>
  </section>

  <!-- ===== ENGINEERING ANALYSIS ===== -->

  <section>
    <h2>Discharge Valve Analysis</h2>

    <p>
      My analysis focused on the relationship between
      chamber pressure, downstream pressure, valve
      opening area, and discharge mass flow rate.
    </p>

    <div class="fluid-process">

      <div class="fluid-process-item">
        <span class="fluid-process-number">01</span>
        <div>
          <strong>Determine the Valve Opening Condition</strong>
          <p>
            Applied a force balance to determine when
            the pressure force acting on the exhaust
            valve exceeds its closing resistance,
            allowing compressed gas to exit.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">02</span>
        <div>
          <strong>Define a Moving Control Volume</strong>
          <p>
            Applied Reynolds Transport Theorem to
            account for the changing volume and density
            of the gas trapped between the rotating
            vanes during discharge.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">03</span>
        <div>
          <strong>Model the Discharge Flow Rate</strong>
          <p>
            Combined Bernoulli's equation and
            conservation of mass to approximate the
            discharge mass flow rate, assuming
            quasi-steady flow and small density
            changes across the valve.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">04</span>
        <div>
          <strong>Evaluate Design Parameters</strong>
          <p>
            Examined how the valve opening area and
            pressure difference influence discharge
            flow, highlighting the importance of
            valve geometry in pump design.
          </p>
        </div>
      </div>

    </div>

    <div class="fluid-results">

      <div class="fluid-result">
        <span class="fluid-result-value">2&times;</span>
        <span class="fluid-result-label">
          Predicted mass flow rate when the valve
          opening area is doubled.
        </span>
      </div>

      <div class="fluid-result">
        <span class="fluid-result-value">+41%</span>
        <span class="fluid-result-label">
          Predicted increase in mass flow rate when
          the pressure difference is doubled.
        </span>
      </div>

    </div>

    <p class="fluid-note">
      Theoretical predictions based on the simplified
      discharge model, holding all other parameters
      constant. These results were not experimentally
      measured.
    </p>

    <p>
      These results demonstrate that the discharge
      mass flow rate is directly proportional to
      the valve opening area but proportional to
      the square root of the pressure difference.
      This highlights how valve geometry can
      influence overall pump performance.
    </p>
  </section>

  <!-- ===== MECHANICAL DISSECTION ===== -->

  <section>
    <h2>Mechanical Dissection</h2>

    <p>
      As a team, we disassembled the vacuum pump
      to examine its internal construction and
      identify how its mechanical components
      contribute to its fluid-mechanical operation.
    </p>

    <div class="fluid-video">
      <iframe
        src="https://drive.google.com/file/d/1BoTR0ygx7-umnwYDB0TK_7d3A4EU5U-g/preview"
        title="Rotary-Vane Vacuum Pump Mechanical Dissection"
        loading="lazy"
        allow="autoplay; fullscreen"
        allowfullscreen>
      </iframe>
    </div>

    <a
      class="fluid-video-link"
      href="https://drive.google.com/file/d/1BoTR0ygx7-umnwYDB0TK_7d3A4EU5U-g/view?usp=sharing"
      target="_blank"
      rel="noopener noreferrer">
      Watch on Google Drive
    </a>

    <div class="fluid-process">

      <div class="fluid-process-item">
        <span class="fluid-process-number">01</span>
        <div>
          <strong>Disassemble the Housing</strong>
          <p>
            Opened the pump and examined how its
            internal components were arranged.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">02</span>
        <div>
          <strong>Identify the Internal Mechanisms</strong>
          <p>
            Examined the rotor, sliding vanes,
            chamber, inlet, and outlet.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">03</span>
        <div>
          <strong>Analyze the Fluid Motion</strong>
          <p>
            Investigated how changing chamber
            volume produces airflow and
            pressure differences.
          </p>
        </div>
      </div>

      <div class="fluid-process-item">
        <span class="fluid-process-number">04</span>
        <div>
          <strong>Connect Theory to Design</strong>
          <p>
            Connected the mechanical components
            and pump geometry to the fluid
            mechanics behind vacuum generation.
          </p>
        </div>
      </div>

    </div>
  </section>

  <!-- ===== KEY TAKEAWAYS ===== -->

  <section>
    <h2>Key Takeaways</h2>

    <p>
      This project strengthened my ability to apply
      theoretical fluid mechanics concepts to a
      real mechanical system. I gained experience
      defining moving control volumes, developing
      mathematical models, and making engineering
      assumptions to simplify complex fluid behavior.
    </p>

    <p>
      Through my discharge valve analysis, I gained
      a better understanding of how individual
      component design decisions can influence
      the performance of an entire system.
      Working with my teammates also helped me
      develop my ability to communicate technical
      concepts and combine individual analyses
      into a larger engineering investigation.
    </p>

    <div class="fluid-skills">
      <span class="fluid-skill">Fluid Mechanics</span>
      <span class="fluid-skill">Mathematical Modeling</span>
      <span class="fluid-skill">Control Volume Analysis</span>
      <span class="fluid-skill">Mechanical Dissection</span>
      <span class="fluid-skill">Force and Pressure Analysis</span>
      <span class="fluid-skill">Engineering Design</span>
      <span class="fluid-skill">Technical Communication</span>
    </div>
  </section>

    <!-- ===== TEAM PHOTO ===== -->

  <section>
    <h2>Meet the Team</h2>

    <figure style="max-width: 800px; margin: 24px auto;">
      <img
        src="{{ '/assets/images/fluids_team.jpeg' | relative_url }}"
        alt="MAE 3230 Fluid-Mechanical Dissection Team"
      >
      <figcaption>
        Our MAE 3230 Fluid-Mechanical Dissection team,
        Fall 2026.
      </figcaption>
    </figure>
  </section>

</div>
