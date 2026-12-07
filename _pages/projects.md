---
layout: default
title: Projects
permalink: /projects/
---

<style>
/* ===== PROJECTS PAGE ===== */

.projects-page {
  width: 85vw;
  max-width: 900px;
  margin-left: 50%;
  transform: translateX(-50%);
  padding: 45px 0 90px;
  font-family: "Helvetica Neue", Arial, sans-serif;
  color: #222;
}

.projects-page * {
  box-sizing: border-box;
}

.projects-page a {
  color: inherit;
  text-decoration: none;
}

/* ===== INTRODUCTION ===== */

.projects-intro {
  margin-bottom: 42px;
}

.projects-label {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 22px;
}

.projects-intro h1 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(38px, 4vw, 52px);
  font-weight: 700;
  letter-spacing: -0.045em;
  line-height: 1.15;
  margin: 0 0 20px;
}

.projects-intro p {
  max-width: 800px;
  font-size: 18px;
  line-height: 1.7;
  color: #666;
  margin: 0;
}

/* ===== PROJECT GRID ===== */

.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: 26px;
  row-gap: 55px;
}

.project-card {
  display: block;
  min-width: 0;
}

/* ===== CENTER LAST PROJECT IF ALONE ===== */

@media (min-width: 701px) {
  .projects-grid > .project-card:last-child:nth-child(odd) {
    grid-column: 1 / -1;
    width: calc((100% - 26px) / 2);
    justify-self: center;
  }
}

/* ===== PROJECT IMAGES ===== */

.project-image-wrap {
  width: 100%;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 12px;
  background: #f0f0f0;
}

.project-image-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}

.project-card:hover img {
  transform: scale(1.035);
}

.project-image-placeholder {
  width: 100%;
  height: 100%;
  display: grid;
  place-items: center;
  padding: 30px;
  background: #213d55;
  color: white;
  text-align: center;
  font-size: 28px;
  font-weight: 700;
}

/* ===== PROJECT TITLES ===== */

.project-heading {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 12px;
  margin-top: 17px;
}

.project-heading h2 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 27px;
  font-weight: 700;
  letter-spacing: -0.8px;
  line-height: 1.2;
  margin: 0;
}

.project-year {
  font-size: 14px;
  color: #999;
  white-space: nowrap;
}

.project-description {
  font-size: 15px;
  color: #777;
  line-height: 1.6;
  margin-top: 10px;
}

/* ===== FOOTER ===== */

.projects-page .projects-footer {
  margin-top: 90px;
  padding: 28px 0 0;
  border-top: 1px solid #ddd;
  border-bottom: none;
  background: transparent !important;
  background-color: transparent !important;
  box-shadow: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  font-family: "Helvetica Neue", Arial, sans-serif;
  font-size: 14px;
  color: #888;
}

.projects-footer-links {
  display: flex;
  align-items: center;
  gap: 30px;
}

.projects-page .projects-footer a {
  color: #888;
  text-decoration: none;
  transition: color 0.2s ease;
}

.projects-page .projects-footer a:hover {
  color: #222;
}

.projects-page footer.projects-footer {
  background: none !important;
  color: #888 !important;
}

/* ===== MOBILE ===== */

@media (max-width: 700px) {
  .projects-page {
    width: calc(100% - 36px);
    padding: 50px 0 70px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
    row-gap: 45px;
  }

  .projects-intro {
    margin-bottom: 40px;
  }

  .projects-intro h1 {
    font-size: 38px;
  }

  .projects-intro p {
    font-size: 16px;
  }

  .project-heading h2 {
    font-size: 25px;
  }

  .project-image-placeholder {
    font-size: 22px;
  }

  .projects-page .projects-footer {
    font-size: 12px;
    gap: 12px;
  }

  .projects-footer-links {
    gap: 18px;
  }
}
</style>

<div class="projects-page" id="top">

  <section class="projects-intro">
    <h1>Explore My Work!</h1>
    <p>
      From CAD models and technical drawings to hands-on prototypes, each project shows how I work through design challenges and bring my ideas to life.
    </p>
  </section>

  <div class="projects-grid">

    <!-- 1. ISS MIMIC -->
    <a class="project-card"
       href="{{ '/projects/iss-mimic/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/iss-mimic.jpg' | relative_url }}"
             alt="ISS Mimic">
      </div>
      <div class="project-heading">
        <h2>ISS Mimic</h2>
        <span class="project-year">2026</span>
      </div>
      <p class="project-description">
        Gear Design · Mechanical Systems · Robotics
      </p>
    </a>

    <!-- 2. SUBMERSIBLE-->
    <a class="project-card"
       href="{{ '/projects/submersible/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/submersible.png' | relative_url }}"
             alt="Submersible">
      </div>
      <div class="project-heading">
        <h2>Submersible</h2>
        <span class="project-year">2026</span>
      </div>
      <p class="project-description">
        Underwater Robotics · CAD · Prototyping
      </p>
    </a>

    <!-- 3. SMARTSWEEP -->
    <a class="project-card"
       href="{{ '/projects/smart-sweep/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/smartsweep.png' | relative_url }}"
             alt="SmartSweep">
      </div>
      <div class="project-heading">
        <h2>SmartSweep</h2>
        <span class="project-year">2026</span>
      </div>
      <p class="project-description">
        Product Development · Mechanical Design
      </p>
    </a>

    <!-- 4. AR KART -->
    <a class="project-card"
       href="{{ '/projects/ar-kart/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/ar-kart.png' | relative_url }}"
             alt="AR Kart">
      </div>
      <div class="project-heading">
        <h2>AR Kart</h2>
        <span class="project-year">2025</span>
      </div>
      <p class="project-description">
        Steering Geometry · CAD · 3D Printing
      </p>
    </a>

    <!-- 5. FLUID-MECHANICAL DISSECTION -->
    <a class="project-card"
       href="{{ '/projects/fluid-mechanical-dissection/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/vacuum_pump.JPG' | relative_url }}"
             alt="Fluid-Mechanical Dissection">
      </div>
      <div class="project-heading">
        <h2>Fluid-Mechanical Dissection</h2>
        <span class="project-year">2026</span>
      </div>
      <p class="project-description">
        Fluid Systems · Engineering Analysis
      </p>
    </a>

    <!-- 6. TORQUE WRENCH -->
    <a class="project-card"
      href="{{ '/projects/torque-wrench/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/torque-wrench.png' | relative_url }}"
            alt="Torque Wrench Design">
      </div>
      <div class="project-heading">
        <h2>Torque Wrench Design</h2>
        <span class="project-year">2026</span>
      </div>
      <p class="project-description">
        Material Selection · Mechanical Design · FEA
      </p>
    </a>

    <!-- 7. HEAT EXCHANGER -->
    <a class="project-card"
       href="{{ '/projects/heat-exchanger/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/heat-exchanger.jpg' | relative_url }}"
             alt="Heat Exchanger">
      </div>
      <div class="project-heading">
        <h2>Heat Exchanger</h2>
        <span class="project-year">2025</span>
      </div>
      <p class="project-description">
        Thermal Systems · Heat Transfer · Design
      </p>
    </a>

    <!-- 8. SALEM -->
    <a class="project-card"
       href="{{ '/projects/salem/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/salem.png' | relative_url }}"
             alt="Fire suppression machine">
      </div>
      <div class="project-heading">
        <h2>SALEM (Semi-Autonomous Lightweight Extinguishing Machine)</h2>
        <span class="project-year">2024</span>
      </div>
      <p class="project-description">
        Robotics · Prototyping
      </p>
    </a>

    <!-- 9. CARGO TRANSPORT SYSTEM-->
    <a class="project-card"
       href="{{ '/projects/cargo-transport/' | relative_url }}">
      <div class="project-image-wrap">
        <img src="{{ '/assets/images/cargo_transport.jpg' | relative_url }}"
             alt="CARGO TRANSPORT SYSTEM">
      </div>
      <div class="project-heading">
        <h2>Cargo Transport System</h2>
        <span class="project-year">2023</span>
      </div>
      <p class="project-description">
        Hoist Design · Pulleys · Color Sensing
      </p>
    </a>

  </div>

  <div class="projects-footer">
    <span>© 2026 Jenny Wu</span>

    <nav class="projects-footer-links"
         aria-label="Footer navigation">
      <a href="{{ '/' | relative_url }}">About</a>
      <a href="#top">Projects</a>
      <a href="{{ '/assets/images/Resume.pdf' | relative_url }}"
         target="_blank"
         rel="noopener noreferrer">CV</a>
    </nav>
  </div>

</div>