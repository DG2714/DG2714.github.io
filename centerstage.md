---
layout: single
title: "2023-2024 CENTERSTAGE with FTC Team Area 52, 18227"
permalink: /centerstage/
classes: wide
---

During the 2023–2024 *CENTERSTAGE presented by RTX* season, I served as **Co-Captain, Design Lead, and Drive Coach** for FTC Team 18227, **Area 52** (Plano, Texas). Opening our season by sweeping the **B&T League Tournament** alongside **18270 RoboPlayers**—repeating our POWERPLAY dominance to win **Winning Alliance Captain** and **1st Place Inspire Award**—our robot **Vulcan** carried us through North Texas and Texas State to our **first-ever FIRST World Championship** appearance in Houston's Franklin Division.

<div class="stat-strip">
  <div class="stat-card">
    <strong>FIRST World Championship</strong>
    <span>8–2 Quals · Alliance 4 (1st Pick) · Franklin Division Semifinalist · 2nd Place Think Award</span>
  </div>
  <div class="stat-card">
    <strong>Texas State Championship</strong>
    <span>Motivate Award (1st Place) · Division Semifinalist (1st Pick)</span>
  </div>
  <div class="stat-card">
    <strong>B&amp;T League &amp; Regional</strong>
    <span>B&amp;T League Winning Alliance Captain &amp; Inspire 1st · North Texas Finalist Alliance &amp; Connect 2nd</span>
  </div>
</div>

---

<h2 class="section-title">Off-Season R&amp;D: Differential Swerve &amp; FLYSET</h2>
<hr class="section-divider">

Before CENTERSTAGE kicked off, I spent the summer after POWERPLAY engineering a coaxial **differential swerve drivetrain** to explore full holonomic agility without sacrificing pushing torque. Using dual motors per module coupled through bevel gears, each pod could steer and drive simultaneously depending on relative motor velocity.

I presented the drivetrain architecture and control trade-offs at the annual **FLYSET Workshop**, hosted by Hall of Fame FTC Team 8565 **Technicbots** in Plano, and fabricated an initial single-pod hardware prototype. When the CENTERSTAGE game dropped, we elected to table the full swerve chassis in favor of a proven Mecanum platform so we could lock down drivetrain reliability early and focus build hours on scoring mechanisms.

<div class="media-gallery">
  <div class="media-item">
    <img src="/images/diffy_swerve_cad.jpg" alt="Differential Swerve Drivetrain CAD Assembly">
    <div class="media-caption">Dual-Pod Differential Swerve CAD</div>
  </div>
  <div class="media-item">
    <img src="/images/diffypod.JPG" alt="Physical Differential Swerve Pod Prototype">
    <div class="media-caption">Initial Bevel-Gear Pod Prototype</div>
  </div>
  <div class="media-item">
    <img src="/images/flyset.JPG" alt="Presenting at the FLYSET Workshop hosted by Technicbots">
    <div class="media-caption">Technical Presentation at FLYSET</div>
  </div>
</div>

---

<h2 class="section-title">Season Kickoff &amp; Subsystem Delegation</h2>
<hr class="section-divider">

<div class="feature-section">
  <div class="feature-image">
    <img src="/images/2022brainstorming.JPG" alt="Subsystem Kickoff Brainstorming Whiteboard">
  </div>
  <div class="feature-text">
    <h3>Structuring the Build Pipeline</h3>
    <p>CENTERSTAGE challenged teams to pick up hexagonal plastic Pixels, score them onto an inclined Alliance Backdrop in specific Mosaic patterns, launch paper Drones over the center Truss, and suspend from field Rigging during Endgame—all inside an 18-inch starting cube.</p>
    <p>Stepping into the <strong>Co-Captain and Design Lead</strong> roles, I adapted our structured whiteboard delegation workflow at kickoff to split the robot into parallel sub-teams. While teammates owned the Mecanum chassis, vertical linear slides, Endgame rigging lift, and paper Drone launcher, I took direct ownership of the primary <strong>pixel intake, transfer, and outtake system</strong>.</p>
  </div>
</div>

---

<h2 class="section-title">End-Effector Evolution: 3-Stage to 3-Piece Arm &amp; Claw</h2>
<hr class="section-divider">

My initial architecture separated pixel handling into a **three-stage pipeline**: a dedicated front ground intake, an internal transfer chute/carriage, and an upper backdrop outtake claw. While functional on paper, the three-stage layout introduced excessive actuator count, tight packaging conflicts around the linear slides, and too many handoff failure points between stages.

<div class="media-gallery">
  <div class="media-item">
    <img src="/images/intakeclaw.JPG" alt="Early Dedicated Ground Intake Prototype">
    <div class="media-caption">Stage 1: Dedicated Intake Concept</div>
  </div>
  <div class="media-item">
    <img src="/images/transfer.JPG" alt="Internal Pixel Transfer Mechanism">
    <div class="media-caption">Stage 2: Internal Transfer Assembly</div>
  </div>
  <div class="media-item">
    <img src="/images/claws.JPG" alt="Dual Outtake Claws Prototype">
    <div class="media-caption">Stage 3: Dual Backdrop Outtake</div>
  </div>
</div>

<div class="feature-section">
  <div class="feature-text">
    <h3>Pivoting to a Unified Arm &amp; Dual C-Claw</h3>
    <p>To eliminate mid-robot transfers altogether, I scrapped the three-stage concept and redesigned the manipulator around a single rotating arm with an articulated wrist and dual-pixel C-claw. Eliminating intermediate handoffs cut cycle times and dramatically simplified wiring and maintenance.</p>
    <p>The finalized arm was fabricated in <strong>three modular 3D-printed sections</strong> (color-coded by segment in CAD/print iterations) paired with a geared servo wrist, allowing the claw to grab two pixels cleanly from the floor or human-player stack and swing directly onto the angled Backdrop.</p>
  </div>
  <div class="feature-image">
    <img src="/images/centerstage_final_arm.jpg" alt="Final 3-Piece Color-Coded 3D Printed Arm and Dual Claw" style="max-width: 70%; margin: 0 auto; display: block;">
  </div>
</div>

---

<h2 class="section-title">Active Intake Prototyping &amp; Pre-Worlds Trade-Off</h2>
<hr class="section-divider">

Once the arm-and-claw architecture stabilized, I prototyped an active intake assist mounted ahead of the C-claw to pull pixels in faster without requiring millimeter-level driver alignment. The first CAD iteration (`v1`) combined **vertical and horizontal bootkickers / compliant stars** to corral pixels from multiple angles. After belt-testing the physical printed arm subassembly on the shop floor, I refined the final CAD (`v2`) to **4x bootkicker wheels mounted vertically only**, packaged cleanly along dual intake rails engraved for Area 52.

Although the active sweep worked during shop testing, the cantilevered hardware transferred noticeable bending strain into our custom **Delrin sideplates** during rapid cycles and wall contact. Prioritizing structural integrity for multi-day championship play, we removed the active intake aid before departing for the World Championship.

<div class="media-gallery">
  <div class="media-item">
    <img src="/images/active_v1.jpg" alt="Active Intake Assist v1 CAD">
    <div class="media-caption">v1 CAD: Vertical &amp; Horizontal Compliant Stars</div>
  </div>
  <div class="media-item">
    <img src="/images/active_v1part.jpg" alt="Active Intake Belt Drive Physical Prototype">
    <div class="media-caption">v1 Hardware: Belt-Driven Arm Test</div>
  </div>
  <div class="media-item">
    <img src="/images/active_v2.jpg" alt="Active Intake Assist v2 4x Vertical Bootkicker Wheels CAD">
    <div class="media-caption">v2 CAD: 4x Vertical Bootkicker Wheels</div>
  </div>
</div>

---

<h2 class="section-title">Drive Coaching &amp; Hexagonal Backdrop Strategy</h2>
<hr class="section-divider">

<div class="feature-section">
  <div class="feature-text">
    <p>Continuing as <strong>Drive Coach</strong>, my strategic workload scaled significantly from POWERPLAY's vertical cones to CENTERSTAGE's <strong>hexagonal Backdrop</strong>. Every match required coordinating three distinct scoring layers simultaneously:</p>
    <ul>
      <li><strong>Autonomous Randomization:</strong> Reading the team prop / randomized <strong>Spike Mark</strong> to place purple and yellow pixels on the exact target locations before crossing into TeleOp.</li>
      <li><strong>Set Lines &amp; Mosaics:</strong> Calling pixel colors and exact hex coordinates in real time so our two robots built <strong>3-pixel non-white Mosaics</strong> (Green, Yellow, Purple) while crossing horizontal <strong>Set Lines</strong> for bonus points without blocking each other's placements.</li>
      <li><strong>Endgame Sequencing:</strong> Timing the transition out of backdrop cycles so both robots cleared the Truss cleanly for <strong>Drone</strong> launches into the Landing Zones and <strong>Rigging</strong> suspension.</li>
    </ul>
  </div>
  <div class="feature-image">
    <img src="/images/ftcstrategy.jpg" alt="Laminated CENTERSTAGE Field Strategy Whiteboard">
    <div class="media-caption">Dry-Erase Field Map for Pre-Match Alliance Coordination</div>
  </div>
</div>

<div class="media-full">
  <img src="/images/strategypizelboard.jpeg" alt="CENTERSTAGE Mosaic and Pixel Cycle Strategy Board">
  <div class="media-caption">Mosaic Planner: 3 Mosaics &amp; 2 Set Lines Mapped by Cycle</div>
</div>

---

<h2 class="section-title">FIRST World Championship: Franklin Division</h2>
<hr class="section-divider">

<div class="feature-section">
  <div class="feature-image">
    <img src="/images/centerstage_image.jpeg" alt="Vulcan Final Competition Robot for 2024 Worlds">
  </div>
  <div class="feature-text">
    <h3>Vulcan on the World Stage</h3>
    <p>Qualifying for the <strong>2024 FIRST World Championship</strong> in Houston marked Area 52's first appearance at Worlds. Fielded with Delrin sideplates, dual-pixel claw, linear slides, vision camera, and streamlined wiring, <strong>Vulcan</strong> entered the Franklin Division tuned for consistency.</p>
    <p>As Drive Coach, I spent evenings after competition hours organizing cross-regional practice sessions—gathering alliance partners and international teams (including <strong>FTC 19162 YaKu</strong> from Almaty, Kazakhstan) onto portable fields set up in hotel conference rooms to synchronize autonomous paths, Spike Mark clearances, and cycle lanes.</p>
  </div>
</div>

Our preparation paid off on the Franklin Division field: Area 52 posted an **8–2 qualification record**, earned **2nd Place for the Franklin Division Think Award**, and was selected as the **1st Pick of Alliance 4** by Alliance Captain **16460 GEarheads** (Brookfield, WI) alongside **8719 Quantum Leap** (Mason, OH), advancing to the **Franklin Division Semifinals**.

<div class="media-gallery media-gallery--2col">
  <div class="media-item">
    <img src="/images/yaku.jpg" alt="Area 52 and FTC 19162 YaKu Before Match">
    <div class="media-caption">Photo Before Our Match Together with FTC 19162 YaKu (Kazakhstan)</div>
  </div>
  <div class="media-item">
    <img src="/images/worlds_semifinal.jpg" alt="Franklin Division Semifinal 1 Match 2 Alliance 4 Lineup">
    <div class="media-caption">Franklin Division Semifinal 1 Match 2 (Alliance 4: 16460, 18227, 8719)</div>
  </div>
</div>

---

<a href="/outreach/" class="outreach-card">
  <img src="/images/plano2023.jpg" alt="Area 52 Community Robotics Demonstration">
  <div class="outreach-content">
    <h3>Community STEM Outreach &amp; Leadership</h3>
    <p>Alongside building Vulcan, our team ran hands-on robotics demonstrations, workshops, and mentorship programs across North Texas—contributing to Area 52 winning 1st Place Motivate at Texas State and 2nd Place Connect at the North Texas Regional Championship.</p>
  </div>
</a>
