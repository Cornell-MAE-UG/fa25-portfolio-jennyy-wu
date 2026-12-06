---
layout: project
title: Submersible
permalink: /projects/submersible-xrp/
description: Cornell Cup Robotics — Underwater Robotics and Mechanical Design
technologies: [Fusion 360, CAD, 3D Printing, Rack-and-Pinion, Buoyancy, Waterproofing, Robotics, MATLAB, System Dynamics, Feedback Control]
---

<style>
/* ===== PAGE LAYOUT ===== */

.sub-page {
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

.sub-page * {
  box-sizing: border-box;
}

.sub-page .sub-main-title {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(42px, 5vw, 56px);
  font-weight: 700;
  letter-spacing: -0.045em;
  margin: 0 0 16px;
}

.sub-page h2 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(29px, 3vw, 38px);
  font-weight: 400;
  letter-spacing: -0.035em;
  line-height: 1.25;
  margin: 0 0 18px;
}

.sub-page h3 {
  font-size: 20px;
  font-weight: 500;
  margin: 26px 0 14px;
}

.sub-page p {
  font-size: 16px;
  line-height: 1.85;
  color: #444;
  margin: 0 0 14px;
}

.sub-page section {
  margin-bottom: 48px;
}

.sub-text {
  max-width: 800px;
  margin: 0 auto;
}

/* ===== PROJECT METADATA ===== */

.sub-meta {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
  padding: 20px 0;
  margin: 0 auto 30px;
  border-top: 1px solid #e6e6e6;
  border-bottom: 1px solid #e6e6e6;
}

.sub-meta-heading {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: #999;
  margin-bottom: 8px;
}

.sub-meta-value {
  font-size: 14px;
  line-height: 1.6;
  color: #333;
}

/* ===== IMAGES ===== */

.sub-page figure {
  margin: 0;
  min-width: 0;
}

.sub-page img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 4px;
}

.sub-page figcaption {
  font-size: 12px;
  line-height: 1.65;
  color: #888;
  margin-top: 9px;
}

.sub-hero {
  width: 70%;
  max-width: 630px;
  margin: 24px auto !important;
}

.sub-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  max-width: 800px;
  margin: 24px auto;
  align-items: start;
}

.sub-gallery figure {
  width: 100%;
}

.sub-gallery img {
  height: 280px;
  object-fit: contain;
}

.sub-full {
  max-width: 800px;
  margin: 24px auto !important;
}

/* ===== BALLAST PHOTOS ===== */

.sub-ballast-gallery {
  max-width: 800px;
  gap: 22px;
}

.sub-ballast-gallery img {
  width: 100%;
  height: 300px;
  object-fit: contain;
  background: #f7f7f6;
}

/* ===== IMAGE PLACEHOLDERS ===== */

.sub-placeholder {
  width: 100%;
  aspect-ratio: 4 / 3;
  background: #f5f5f3;
  border: 1px dashed #d5d5d2;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 25px;
  text-align: center;
}

.sub-placeholder.wide {
  aspect-ratio: 16 / 9;
}

.sub-placeholder-icon {
  font-size: 27px;
  font-weight: 300;
  color: #aaa;
  margin-bottom: 12px;
}

.sub-placeholder-title {
  font-size: 14px;
  font-weight: 600;
  color: #777;
  margin-bottom: 8px;
}

.sub-placeholder-note {
  font-size: 12px;
  line-height: 1.6;
  color: #aaa;
  max-width: 300px;
}

/* ===== ENGINEERING DETAILS ===== */

.sub-specs {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin: 24px auto;
}

.sub-spec {
  background: #f7f7f6;
  padding: 24px 15px;
  border-radius: 4px;
}

.sub-spec-number {
  font-size: 30px;
  font-weight: 600;
  letter-spacing: -1px;
  margin-bottom: 7px;
}

.sub-spec-name {
  font-size: 12px;
  line-height: 1.5;
  color: #777;
}

.sub-equation {
  max-width: 800px;
  background: #f7f7f6;
  padding: 28px 20px;
  margin: 24px auto;
  border-radius: 4px;
}

.sub-equation-main {
  font-size: clamp(20px, 3vw, 29px);
  font-weight: 500;
  margin-bottom: 10px;
}

.sub-equation-note {
  font-size: 12px;
  line-height: 1.7;
  color: #888;
}

.sub-project-note {
  font-size: 12px !important;
  color: #888 !important;
  letter-spacing: 0.02em;
}

/* ===== ALIGN SHARED PAGE FOOTER ===== */

.page-content > .wrapper,
.page-content > .container,
main.page-content > .wrapper {
  width: 85vw !important;
  max-width: 900px !important;
  box-sizing: border-box;
}

/* ===== MOBILE ===== */

@media (max-width: 700px) {
  .sub-page {
    width: calc(100% - 36px);
    padding: 20px 0 60px;
  }

  .sub-page section {
    margin-bottom: 38px;
  }

  .sub-meta {
    gap: 10px;
  }

  .sub-meta-value {
    font-size: 13px;
  }

  .sub-hero {
    width: 100%;
  }

  .sub-gallery,
  .sub-specs {
    grid-template-columns: 1fr;
  }

  .sub-gallery img,
  .sub-ballast-gallery img {
    height: auto;
    max-height: 360px;
  }

  .sub-page p {
    font-size: 15px;
  }

  .page-content > .wrapper,
  .page-content > .container,
  main.page-content > .wrapper {
    width: calc(100% - 36px) !important;
  }
}
</style>

<div class="sub-page">

  <!-- ===== TITLE ===== -->

  <h1 class="sub-main-title">Submersible</h1>

  <!-- ===== PROJECT OVERVIEW ===== -->

  <section id="overview">

    <div class="sub-meta">

      <div>
        <div class="sub-meta-heading">Role</div>
        <div class="sub-meta-value">
          MechE
        </div>
      </div>

      <div>
        <div class="sub-meta-heading">Year</div>
        <div class="sub-meta-value">
          2026–Present
        </div>
      </div>

      <div>
        <div class="sub-meta-heading">Team</div>
        <div class="sub-meta-value">
          Cornell Cup Robotics
        </div>
      </div>

    </div>

    <h2>Project Overview</h2>

    <div class="sub-text">
      <p>
        The Submersible is an underwater robot developed by
        Cornell Cup Robotics in collaboration with EarthEcho
        to collect water samples for microplastics research.
        The robot combines a waterproof enclosure, dual
        thrusters, and a syringe-based ballast system to
        control its movement and depth.
      </p>

      <p>
        My work focuses on mechanical design, CAD modeling,
        rapid prototyping, waterproofing, and system
        integration. Throughout development, I worked on
        designing and manufacturing mechanical components,
        troubleshooting assembly issues, and improving
        the robot's overall functionality.
      </p>
    </div>

    <figure class="sub-hero">
      <img
        src="{{ '/assets/images/submersible.png' | relative_url }}"
        alt="Submersible underwater robotics project"
      >
      <figcaption>
        Figure 1. Cornell Cup Robotics Submersible.
      </figcaption>
    </figure>

  </section>

  <!-- ===== MECHANICAL DESIGN ===== -->

  <section id="system-design">

    <h2>Mechanical Design &amp; System Integration</h2>

    <div class="sub-text">
      <p>
        The robot was designed around a cylindrical
        waterproof enclosure containing the electronics,
        motors, and syringe mechanisms. Two external
        thrusters provide propulsion and steering, while
        three internal syringes control buoyancy and
        collect water samples.
      </p>

      <p>
        Using Fusion 360, I developed mechanical components
        that considered structural support, component
        clearance, accessibility, and ease of assembly.
        The designs were refined through multiple
        iterations of CAD modeling and 3D printing.
      </p>
    </div>

    <h3>External Chassis &amp; Thruster Mounts</h3>

    <div class="sub-text">
      <p>
        The external chassis was designed to wrap around
        the cylindrical housing and securely support
        two thrusters. The split-ring design allows
        the assembly to be installed and removed
        without modifying the main enclosure.
      </p>

      <p>
        Triangular supports reinforce the thruster
        mounting arms while minimizing unnecessary
        material. The symmetrical placement of the
        thrusters allows the robot to move forward
        with equal thrust and turn using differential
        thrust.
      </p>
    </div>

    <div class="sub-gallery">

      <figure>
        <img
          src="{{ '/assets/images/sub_mount_cad.png' | relative_url }}"
          alt="External chassis CAD model"
          loading="lazy"
        >
        <figcaption>
          Split-ring chassis with reinforced thruster mounts.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_thruster_cad.png' | relative_url }}"
          alt="Complete dual-thruster CAD assembly"
          loading="lazy"
        >
        <figcaption>
          Integrated chassis, thrusters, and keel.
        </figcaption>
      </figure>

    </div>

    <h3>Keel Design</h3>

    <div class="sub-text">
      <p>
        The keel was designed with rounded edges
        and a recessed mounting interface. Its removable
        design allows the external assembly to be
        modified independently of the main housing.
        The mounting holes provide a secure connection
        between the fin and chassis.
      </p>
    </div>

    <figure class="sub-full">
      <img
        src="{{ '/assets/images/sub_fin_cad.png' | relative_url }}"
        alt="Keel CAD model"
        loading="lazy"
        style="max-height: 340px; object-fit: contain;"
      >
      <figcaption>
        Keel geometry and mounting features.
      </figcaption>
    </figure>

    <h3>Manufacturing &amp; Assembly</h3>

    <div class="sub-text">
      <p>
        The mechanical components were manufactured
        using 3D printing. Physical prototypes allowed
        us to evaluate component fit, mounting alignment,
        structural support, and assembly clearance
        before integrating the complete robot.
      </p>
    </div>

    <div class="sub-gallery">

      <figure>
        <img
          src="{{ '/assets/images/sub_thruster_prototype.png' | relative_url }}"
          alt="Manufactured thruster mounting assembly"
          loading="lazy"
        >
        <figcaption>
          3D-printed chassis with installed thrusters.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_assembly.png' | relative_url }}"
          alt="Internal mechanical assembly"
          loading="lazy"
        >
        <figcaption>
          Assembly and integration of internal components.
        </figcaption>
      </figure>

    </div>

  </section>

    <!-- ===== BALLAST SYSTEM ===== -->

  <section id="ballast">

    <h2>Syringe-Based Ballast System</h2>

    <div class="sub-text">
      <p>
        The ballast system uses two motor-driven syringes
        with rack-and-pinion mechanisms to control the
        robot's buoyancy. Drawing in water increases the
        robot's mass and helps it sink, while expelling
        water helps it rise. A third syringe is dedicated
        to collecting water samples.
      </p>

      <p>
        During development, we considered motor torque,
        gear alignment, syringe friction, ballast capacity,
        and space constraints within the cylindrical enclosure.
      </p>
    </div>

    <figure class="sub-full">
      <img
        src="{{ '/assets/images/sub_ballast.jpeg' | relative_url }}"
        alt="Physical ballast mechanism"
        loading="lazy"
        style="max-height: 340px; object-fit: contain;"
      >
      <figcaption>
        Physical prototype of the rack-and-pinion ballast system.
      </figcaption>
    </figure>

    <h3>Ballast Mechanism Demonstration</h3>

    <div class="sub-text">
      <p>
        The video demonstrates how the motor-driven
        rack-and-pinion mechanism converts rotational
        motion into linear movement of the syringe plunger.
      </p>
    </div>

    <figure class="sub-full">

      <video
        controls
        muted
        playsinline
        preload="metadata"
        style="width: 100%; max-height: 480px; border-radius: 4px;"
      >
        <source
          src="{{ '/assets/videos/ballast_mechanism.mp4' | relative_url }}"
          type="video/mp4"
        >
        Your browser does not support embedded videos.
      </video>

      <figcaption>
        Bench testing of the motor-driven syringe
        actuation mechanism.
      </figcaption>

    </figure>

  </section>

  <!-- ===== WATERPROOFING ===== -->

  <section id="waterproofing">

    <h2>Waterproof Housing Design</h2>

    <div class="sub-text">
      <p>
        Waterproofing was one of the largest challenges
        during development. The cylindrical enclosure
        needed to protect the electronics while allowing
        electrical wiring and tubing to pass through
        the end caps.
      </p>

      <p>
        During initial manufacturing, the port holes
        were drilled before the end caps were fully
        tightened. Once the caps were installed in
        their final positions, the openings no longer
        aligned correctly.
      </p>

      <p>
        We attempted to resolve the issue by redrilling
        the openings and applying sealing material.
        However, these repairs did not provide a
        reliable watertight seal.
      </p>
    </div>

    <div class="sub-gallery">

      <figure>
        <img
          src="{{ '/assets/images/sub_cap_detail.png' | relative_url }}"
          alt="End cap with tubing and electrical connections"
          loading="lazy"
        >
        <figcaption>
          End-cap assembly with external connections.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_cap_front.png' | relative_url }}"
          alt="Front view of submersible end cap"
          loading="lazy"
        >
        <figcaption>
          Port placement and end-cap mounting interface.
        </figcaption>
      </figure>

    </div>

    <h3>Design Iteration</h3>

    <div class="sub-text">
      <p>
        Rather than continuing to repair the original
        enclosure, we began redesigning the housing
        to incorporate the port openings directly
        into the manufactured components.
      </p>

      <p>
        This approach aims to improve alignment,
        reduce potential leak paths, and make assembly
        more consistent while maintaining access
        to the internal electronics and mechanisms.
      </p>
    </div>

  </section>


  <!-- ===== BUOYANCY ===== -->

  <section id="buoyancy">

    <h2>Buoyancy &amp; Housing Optimization</h2>

    <div class="sub-text">
      <p>
        Initial water testing revealed that the
        original housing was too buoyant for the
        available ballast capacity. The large
        enclosure displaced enough water that
        the robot remained positively buoyant.
      </p>

      <p>
        According to Archimedes' principle, the
        buoyant force acting on the robot depends
        on the volume of displaced water:
      </p>
    </div>

    <div class="sub-equation">

      <div class="sub-equation-main">
        F<sub>b</sub> =
        ρ<sub>water</sub>gV<sub>displaced</sub>
      </div>

      <div class="sub-equation-note">
        Buoyant force = water density × gravitational
        acceleration × displaced volume
      </div>

    </div>

    <div class="sub-text">
      <p>
        To address this issue, we began reducing
        the overall housing volume while preserving
        sufficient space for the electronics,
        motors, and syringe mechanisms.
      </p>

      <p>
        The redesign requires balancing internal
        component packaging with the amount of
        water the ballast system can take in.
        The goal is to bring the robot closer to
        neutral buoyancy so that smaller changes
        in ballast mass can control its depth.
      </p>
    </div>

    <figure class="sub-hero">
      <img
        src="{{ '/assets/images/sub_pool.webp' | relative_url }}"
        alt="Submersible prototype during pool testing"
        loading="lazy"
        style="max-height: 500px; object-fit: contain;"
      >
      <figcaption>
        Initial pool testing to evaluate buoyancy
        and mechanical integration.
      </figcaption>
    </figure>

  </section>


  <!-- ===== SYSTEM DYNAMICS ===== -->

<section id="system-dynamics">

  <h2>System Dynamics &amp; Feedback Control</h2>

  <p class="sub-project-note">
    MAE 3260 System Dynamics — Super Sub Bros.
  </p>

  <div class="sub-text">
    <p>
      Alongside the mechanical development of the Submersible,
      I studied the robot's motion as part of MAE 3260:
      System Dynamics. Our project explored how differential
      thrust controls underwater movement and how feedback
      control can improve turning performance.
    </p>

    <p>
      Using Newton's laws, differential equations, transfer
      functions, and MATLAB simulations, we modeled the robot's
      forward and rotational motion and compared open-loop,
      proportional (P), and proportional-derivative (PD) control.
    </p>
  </div>

  <h3>Dual-Thruster Motion Model</h3>

  <div class="sub-text">
    <p>
      Equal thrust from both motors produces forward motion
      (surge), while unequal thrust creates a moment that
      rotates the robot (yaw). Hydrodynamic resistance
      opposes both types of motion.
    </p>
  </div>

  <figure class="sub-full">
    <img
      src="{{ '/assets/images/sub_fbd.png' | relative_url }}"
      alt="Dual-thruster free-body diagram"
      loading="lazy"
      style="max-width: 650px; margin: 0 auto;"
    >
    <figcaption>
      Free-body diagram showing thruster forces,
      robot geometry, and rotational motion.
    </figcaption>
  </figure>

  <h3>Mathematical Modeling</h3>

  <div class="sub-text">
    <p>
      The robot was modeled as a rigid body with an estimated
      mass of 8 kg, a housing length of 36 cm, a diameter
      of 16 cm, and a thruster spacing of 25.54 cm.
      Linear hydrodynamic damping was assumed to simplify
      the analysis.
    </p>

    <p>
      <strong>Surge:</strong>
      m(dv/dt) + b<sub>v</sub>v = F<sub>L</sub> + F<sub>R</sub>
    </p>

    <p>
      <strong>Yaw:</strong>
      I<sub>z</sub>(dω/dt) + b<sub>ω</sub>ω =
      (d/2)(F<sub>R</sub> − F<sub>L</sub>)
    </p>

    <p>
      These equations describe how thrust, inertia, and
      hydrodynamic damping affect the robot's velocity
      and heading.
    </p>
  </div>

  <h3>Open-Loop Dynamic Response</h3>

  <div class="sub-gallery">

    <figure>
      <img
        src="{{ '/assets/images/open_loop_surge.png' | relative_url }}"
        alt="Open-loop surge response"
        loading="lazy"
      >
      <figcaption>
        Forward velocity and displacement under constant thrust.
      </figcaption>
    </figure>

    <figure>
      <img
        src="{{ '/assets/images/open_loop_yaw.png' | relative_url }}"
        alt="Open-loop yaw response"
        loading="lazy"
      >
      <figcaption>
        Yaw rate and heading under constant differential thrust.
      </figcaption>
    </figure>

  </div>

  <div class="sub-text">
    <p>
      Forward velocity approaches 0.25 m/s, while yaw rate
      approaches 0.50 rad/s. Although both rates stabilize,
      displacement and heading continue to increase under
      sustained thrust. This demonstrates the need for
      controlling thrust to achieve a desired heading.
    </p>
  </div>

  <h3>90° Turn Simulation</h3>

  <div class="sub-text">
    <p>
      Three control methods were simulated in MATLAB to
      compare their ability to achieve a 90° turn.
      Open-loop control used a timed thrust input, while
      P and PD control used heading feedback.
    </p>
  </div>

  <figure class="sub-full">
    <img
      src="{{ '/assets/images/90_degree_turn.png' | relative_url }}"
      alt="90-degree turn controller comparison"
      loading="lazy"
      style="max-width: 650px; margin: 0 auto;"
    >
    <figcaption>
      Comparison of simulated open-loop, P, and PD heading responses.
    </figcaption>
  </figure>

  <div class="sub-text">
    <p>
      Open-loop control approached 90° slowly, while P control
      responded faster but produced significant overshoot and
      oscillations. PD control increased effective damping,
      improving the overall turning response.
    </p>
  </div>

  <div class="sub-meta">

    <div>
      <div class="sub-meta-heading">Overshoot Reduction</div>
      <div class="sub-meta-value">
        <strong>92.7%</strong>
      </div>
    </div>

    <div>
      <div class="sub-meta-heading">PD Overshoot</div>
      <div class="sub-meta-value">
        <strong>4.60%</strong>
      </div>
    </div>

    <div>
      <div class="sub-meta-heading">PD Settling Time</div>
      <div class="sub-meta-value">
        <strong>7.46 s</strong>
      </div>
    </div>

  </div>

  <div class="sub-text">
    <p>
      PD control reduced overshoot from 63.08% to 4.60%
      and settling time from 32.5 s to 7.46 s.
      These results provide a foundation for implementing
      heading control on the physical robot after
      experimental validation.
    </p>
  </div>

</section>


  <!-- ===== TESTING & RESULTS ===== -->

  <section id="testing">

    <h2>Testing &amp; Results</h2>

    <div class="sub-text">
      <p>
        Initial testing demonstrated the operation
        of the individual thrusters and syringe
        actuation mechanisms. Mechanical assembly
        and pool testing also helped identify
        challenges involving waterproofing,
        buoyancy, and component integration.
      </p>

      <p>
        These results guided subsequent design
        iterations and provided a clearer understanding
        of the requirements for a fully operational
        underwater sampling robot.
      </p>
    </div>

    <div style="
      max-width: 800px;
      margin: 28px auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 18px;
      text-align: left;
    ">

      <div style="
        background: #f7f7f6;
        padding: 24px;
        border-radius: 4px;
      ">
        <h3 style="margin-top: 0;">Completed</h3>

        <p style="font-size: 14px;">
          ✓ Mechanical CAD development<br>
          ✓ 3D-printed prototypes<br>
          ✓ Thruster actuation testing<br>
          ✓ Syringe actuation testing<br>
          ✓ Initial pool testing<br>
          ✓ MATLAB control simulations
        </p>
      </div>

      <div style="
        background: #f7f7f6;
        padding: 24px;
        border-radius: 4px;
      ">
        <h3 style="margin-top: 0;">Next Steps</h3>

        <p style="font-size: 14px;">
          • Validate waterproof enclosure<br>
          • Optimize ballast capacity<br>
          • Measure actual thruster output<br>
          • Implement heading feedback control<br>
          • Verify underwater depth control<br>
          • Demonstrate water sampling
        </p>
      </div>

    </div>

  </section>


  <!-- ===== REFLECTION ===== -->

  <section id="reflection">

    <h2>Engineering Takeaways</h2>

    <div class="sub-text">
      <p>
        This project taught me the importance of
        designing mechanical components with
        manufacturing, assembly, and real-world
        operating conditions in mind.
      </p>

      <p>
        Challenges involving waterproofing and
        buoyancy showed how individual design
        decisions can affect the performance
        of an entire system. Combining hands-on
        prototyping with mathematical modeling
        also helped me better understand the
        relationship between mechanical design
        and feedback control.
      </p>
    </div>

  </section>


  <!-- ===== TEAM ===== -->

  <section id="team">

    <h2>The Team</h2>

    <div class="sub-gallery">

      <figure>
        <img
          src="{{ '/assets/images/sub_team_work.png' | relative_url }}"
          alt="Cornell Cup Robotics team assembling the submersible"
          loading="lazy"
          style="height: 340px; object-fit: cover;"
        >
        <figcaption>
          Mechanical assembly and system integration.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_team.png' | relative_url }}"
          alt="Cornell Cup Robotics Submersible team"
          loading="lazy"
          style="height: 340px; object-fit: cover;"
        >
        <figcaption>
          Cornell Cup Robotics Submersible Team.
        </figcaption>
      </figure>

    </div>

    <p class="sub-project-note">
      Cornell Cup Robotics · Fall 2026
    </p>

  </section>

</div>