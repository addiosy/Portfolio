# 2026 FRC Robot Design — Ramferno (Team 3756)

## Project Overview

This repository showcases the complete CAD design for **Ramferno (FRC Team 3756)**'s 2026 robot. As the lead CAD designer for this project, I was responsible for the end-to-end mechanical architecture, subsystem modeling, and preparation for manufacturing. 

The robot is built on a high-performance swerve platform and optimized for rapid game piece acquisition and high-velocity scoring. The entire project was executed in **OnShape**, utilizing a cloud-based workflow to manage complex assemblies and part studios.

---

## Technical Specifications

| Feature | Component / Detail |
| :--- | :--- |
| **Chassis** | Swerve Drive (SDS MK4i Modules) |
| **Motors** | Kraken X60 (High-torque brushless) |
| **Gearboxes** | AndyMark |
| **Intake** | Motor-driven, "Outside the Frame" dropdown |
| **Shooter** | Fixed Drum Shooter (Turret Prototyped) |
| **Primary Software** | OnShape |

---

## Subsystems Designed

### 1. Swerve Chassis & Bellypan
- **Details:** Utilizes **SDS MK4i swerve modules** powered by **Kraken X60 motors**.
- **Design Focus:** I personally designed the chassis rails and the **1/8" aluminum bellypan**. 
- **Parametric Architecture:** I employed a "Top-Down" design philosophy. While utilizing several interdependent design sketches, I maintained strict global parameters to ensure subsystem alignment. My future workflow focus is to move toward a singular, comprehensive master sketch for every component to further streamline the assembly process.

### 2. Integrated "Drawer-Slider" Hopper & Intake
- **Details:** A motor-driven intake that deploys from within the frame.
- **Design Focus:** I designed a custom **drawer-slider mechanism** for the hopper. As the intake drops, it mechanically slides the hopper outward; the intake's deployed position acts as a natural lock, keeping the hopper extended throughout the match for consistent game piece indexing.
- **Material Science (Compression):** To optimize "squish" and grip, I selected specific wheel durometers based on Shore A hardness values. I utilized **35A wheels** for the intake/indexer for maximum compliance and **50A+ wheels** for the shooter to ensure energy transfer.

### 3. Dual-Roller Drum Shooter
- **Details:** Features a dual-roller setup with **4" 50A+ durometer bottom wheels** (main drive) and **2" 50A+ top wheels**.
- **Engineering Pivot:** Transitioned from a complex turret to a fixed drum shooter to prioritize cycle speed and mechanical reliability. The assembly is managed through several sub-assemblies to minimize OnShape lag and allow for focused development on individual mechanical sections.

### 4. Manufacturing, Tolerancing & FeatureScripts
- **Lessons in Tolerancing:** A key learning milestone in this project was mastering fit and tolerance. After initially designing holes at nominal sizes (e.g., exactly 0.25"), I identified the need for "clearance" tolerancing. I strategically pivoted the team to **1/4" mounting holes** (instead of standard FRC #10) to accommodate school tool availability and provide a robust tolerance buffer for assembly.
- **Automation & Efficiency:** I utilized advanced **OnShape FeatureScripts** to automate complex tasks, including:
    - **FRC Belt & Chain Generators:** Essential for modeling complex power transmission.
    - **Lighten (Part Lightening):** For automated weight reduction.
    - **Julia's FeatureScripts & Origin Cube:** For standardized part orientation and advanced geometry creation.

---

## Technical Leadership & Growth

### The Lead Designer Role
As the primary CAD lead in my first year of FRC, I was responsible for modeling every single component of this 125lb machine. While I worked under the guidance of a dedicated mentor for high-level strategy, I was the one "calling the shots" on the detailed mechanical architecture and manufacturing preparation. 

### Motivation & Responsibility
Leading the CAD for an entire robot involves more than just 3D modeling; it involves managing the mental strain of late nights and the weight of knowing the entire build team relies on my designs to begin their work. My motivation stemmed from a desire to deliver for my team and a goal to pursue engineering at the university level.

### Lessons Learned
This project was a massive learning curve. While I am incredibly proud of the final robot, I recognize a "million things" I can improve on. From correcting tolerancing errors mid-build to refining the master-sketch workflow, this project has built a foundation for my future as a mechanical designer.

---

## Key Skills & Technologies
- **Parametric Modeling Expert:** Managed the robot's digital twin in **OnShape**, preferring its cloud-based collaboration and strong FRC community support for this scale of project.
- **Industrial DFM:** Coordinated with **ARMO Tool** using 3D STEP and 2D technical drawings.
- **Strategic Prototyping:** Evaluated mechanical trade-offs between turreted and fixed-position scoring systems.
- **Workflow Optimization:** Currently refining master-sketching techniques and FeatureScript integration for faster, more reliable design cycles.


---

## Subsystem Views & CAD Renderings

| Subsystem | Front/Top View | Isometric View |
| :--- | :---: | :---: |
| **Complete Assembly** | ![Front View](Images/assembly_front.png) | ![Isometric View](Images/assembly_iso.png) |
| **Intake System** | ![Intake View](Images/intake.png) | ![Intake Isometric](Images/intake_iso.png) |
| **Drum Shooter** | ![Shooter View](Images/shooter.png) | ![Shooter Isometric](Images/shooter_iso.png) |

---

## CAD Files & Documentation

- [**CAD Folder**](./CAD/) — Contains `.step` or `.stl` files of the assembly and individual subsystems.
- [**Blueprints / Drawings**](./CAD/) — Technical drawings prepared for ARMO Tool and in-house manufacturing.
