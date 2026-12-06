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
        To control the robot's buoyancy, we developed
        a ballast system using two syringes driven
        by N20 motors and rack-and-pinion mechanisms.
        Each motor rotates a pinion gear, which drives
        a linear rack connected to the syringe plunger.
        This converts rotational motion into linear
        motion to draw in or expel water.
      </p>

      <p>
        Retracting the plungers draws water into the
        syringes, increasing the robot's mass and
        helping it sink. Extending the plungers expels
        water, decreasing its mass and helping it rise.
        A third syringe is dedicated to collecting
        water samples.
      </p>

      <p>
        The design required consideration of motor
        torque, gear alignment, syringe friction,
        available ballast capacity, and the packaging
        of the mechanisms inside the enclosure.
      </p>
    </div>

    <div class="sub-gallery sub-ballast-gallery">

      <figure>
        <img
          src="{{ '/assets/images/motor_mount.jpeg' | relative_url }}"
          alt="Motor mounting and syringe actuation components"
          loading="lazy"
        >
        <figcaption>
          Motor mounting and syringe actuation components.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_ballast.jpeg' | relative_url }}"
          alt="Physical ballast mechanism"
          loading="lazy"
        >
        <figcaption>
          Physical prototype of the ballast system.
        </figcaption>
      </figure>

    </div>

    <h3>Ballast Mechanism Demonstration</h3>

    <figure class="sub-full">

      <video
        controls
        muted
        playsinline
        preload="metadata"
        style="width: 100%; max-height: 480px; border-radius: 4px;"
      >
        <source
          src="{{ '/assets/images/sub_ballast_demo.mp4' | relative_url }}"
          type="video/mp4"
        >
        Your browser does not support embedded videos.
      </video>

      <figcaption>
        Bench testing of the motor-driven syringe
        actuation mechanism.
      </figcaption>

    </figure>

    <div class="sub-text">
      <p>
        Initial testing successfully demonstrated
        motor-driven syringe actuation. Further
        underwater testing is needed to determine
        whether the available ballast capacity is
        sufficient for reliable depth control.
      </p>
    </div>

  </section>

  <!-- ===== BUOYANCY ===== -->

  <section id="buoyancy">

    <h2>Buoyancy &amp; Housing Optimization</h2>

    <div class="sub-text">
      <p>
        One of the biggest engineering challenges
        was that our original housing was too buoyant.
        Because the enclosure displaced a relatively
        large volume of water, the upward buoyant
        force exceeded the robot's weight, even
        when the ballast syringes were filled.
      </p>

      <p>
        According to Archimedes' principle,
        the buoyant force depends on the volume
        of water displaced by the robot:
      </p>
    </div>

    <div class="sub-equation">
      <div class="sub-equation-main">
        F<sub>b</sub> =
        ρ<sub>water</sub> × g × V<sub>displaced</sub>
      </div>
      <div class="sub-equation-note">
        Buoyant force = water density × gravitational
        acceleration × displaced volume
      </div>
    </div>

    <div class="sub-text">
      <p>
        A larger housing displaces more water and
        therefore experiences a greater upward
        buoyant force. To address this, we began
        redesigning the enclosure with a smaller
        overall volume while preserving enough
        internal space for the electronics, motors,
        and syringe mechanisms.
      </p>

      <p>
        This required balancing the packaging of
        internal components with the amount of
        water the ballast system could take in.
        The goal is to reduce excess buoyancy
        so the syringes can effectively
        control the robot's depth.
      </p>
    </div>

    <div class="sub-gallery">

      <figure>
        <div class="sub-placeholder">
          <div class="sub-placeholder-icon">+</div>
          <div class="sub-placeholder-title">
            Original Housing
          </div>
          <div class="sub-placeholder-note">
            Add CAD view of the initial
            cylindrical enclosure.
          </div>
        </div>
        <figcaption>
          Figure 6. Original housing geometry.
        </figcaption>
      </figure>

      <figure>
        <div class="sub-placeholder">
          <div class="sub-placeholder-icon">+</div>
          <div class="sub-placeholder-title">
            Reduced-Volume Housing
          </div>
          <div class="sub-placeholder-note">
            Add updated CAD design showing
            the more compact enclosure.
          </div>
        </div>
        <figcaption>
          Figure 7. Housing redesign to reduce
          displaced volume.
        </figcaption>
      </figure>

    </div>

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
          src="{{ '/assets/images/sub_cap_detail.webp' | relative_url }}"
          alt="End cap with tubing and electrical connections"
          loading="lazy"
        >
        <figcaption>
          End-cap assembly with external connections.
        </figcaption>
      </figure>

      <figure>
        <img
          src="{{ '/assets/images/sub_cap_front.webp' | relative_url }}"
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
      MAE 3260: System Dynamics — Super Sub Bros.
    </p>

    <div class="sub-text">
      <p>
        Alongside the mechanical development of
        the Submersible, I investigated the robot's
        underwater motion as part of MAE 3260:
        System Dynamics.
      </p>

      <p>
        Our group developed mathematical models
        using Newton's laws, differential equations,
        and transfer functions to describe the
        relationship between thruster inputs,
        forward motion, and rotational motion.
        We then used MATLAB to compare open-loop
        and closed-loop control strategies.
      </p>
    </div>

    <h3>Dual-Thruster Motion Model</h3>

    <div class="sub-text">
      <p>
        When both thrusters generate equal thrust,
        their forces combine to move the robot
        forward. When the thrust differs between
        the two sides, the resulting moment causes
        the robot to rotate about its vertical axis.
      </p>
    </div>

    <figure class="sub-full">
      <img
        src="{{ '/assets/images/sub_fbd.png' | relative_url }}"
        alt="Dual-thruster free-body diagram"
        loading="lazy"
        style="max-height: 420px; object-fit: contain;"
      >
      <figcaption>
        Free-body diagram describing forward motion
        and yaw rotation.
      </figcaption>
    </figure>

    <div class="sub-equation">

      <div class="sub-equation-main">
        F<sub>net</sub> = F<sub>L</sub> + F<sub>R</sub>
      </div>

      <div class="sub-equation-main">
        |τ<sub>yaw</sub>| =
        (d / 2)|F<sub>R</sub> − F<sub>L</sub>|
      </div>

      <div class="sub-equation-note">
        Forward thrust depends on the sum of the
        thruster forces, while the magnitude of
        the turning moment depends on their difference
        and center-to-center spacing, d.
      </div>

    </div>

    <h3>90° Turn Simulation</h3>

    <div class="sub-text">
      <p>
        Using the mathematical model, we simulated
        a commanded 90-degree turn and compared
        three control strategies: timed open-loop
        control, proportional (P) control, and
        proportional-derivative (PD) control.
      </p>

      <p>
        The controllers were evaluated based on
        rise time, overshoot, settling time,
        and required differential thrust.
      </p>
    </div>

    <figure class="sub-full">
      <img
        src="{{ '/assets/images/sub_heading_comparison.webp' | relative_url }}"
        alt="MATLAB comparison of open-loop P and PD heading responses"
        loading="lazy"
      >
      <figcaption>
        Simulated heading responses for a commanded
        90-degree turn.
      </figcaption>
    </figure>

    <div class="sub-specs">

      <div class="sub-spec">
        <div class="sub-spec-number">92.7%</div>
        <div class="sub-spec-name">
          Overshoot reduction<br>
          from P to PD control
        </div>
      </div>

      <div class="sub-spec">
        <div class="sub-spec-number">4.60%</div>
        <div class="sub-spec-name">
          PD controller<br>
          overshoot
        </div>
      </div>

      <div class="sub-spec">
        <div class="sub-spec-number">7.46 s</div>
        <div class="sub-spec-name">
          PD controller<br>
          settling time
        </div>
      </div>

    </div>

    <div class="sub-text">
      <p>
        The open-loop response gradually approached
        the desired heading without overshoot but
        had a relatively slow rise time of 9.76 seconds.
        P control reduced the rise time to 1.43 seconds
        but introduced 63.08% overshoot and significant
        oscillations.
      </p>

      <p>
        Adding derivative feedback increased the
        effective damping of the system, reducing
        overshoot to 4.60% and settling time to
        7.46 seconds. PD control provided the best
        balance between turning speed, accuracy,
        and damping in the simulated system.
      </p>
    </div>

    <h3>Control Effort</h3>

    <figure class="sub-full">
      <img
        src="{{ '/assets/images/sub_control_effort.png' | relative_url }}"
        alt="Differential thrust comparison for open-loop P and PD control"
        loading="lazy"
      >
      <figcaption>
        Required differential thrust for each
        control strategy.
      </figcaption>
    </figure>

    <div class="sub-text">
      <p>
        Both feedback controllers required an
        initial differential thrust of 0.7854 N,
        compared with 0.09469 N for open-loop
        control.
      </p>

      <p>
        P control repeatedly reversed the differential
        thrust to correct heading overshoot.
        PD control produced fewer oscillatory
        corrections because the derivative term
        opposed rotational motion.
      </p>

      <p>
        This analysis connects the robot's mechanical
        design with its dynamic behavior and provides
        a foundation for future implementation
        of heading control.
      </p>
    </div>

    <p class="sub-project-note">
      Results are based on MATLAB simulations.
      Actual thruster capabilities and controller
      performance must be verified through physical testing.
    </p>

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
          src="{{ '/assets/images/sub_team_work.webp' | relative_url }}"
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
          src="{{ '/assets/images/sub_team.webp' | relative_url }}"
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