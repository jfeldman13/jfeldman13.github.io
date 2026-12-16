---
title: "Skateboard Truck and Mount with Generative Design"
excerpt: "A generative design skateboard truck hanger that merges the hanger, axle and brushless motor mount into one lightweight part, studied in AlSi10Mg aluminum and 17-4 PH stainless steel and prototyped in nylon pSLS."
header:
  image: assets/img/hanger_render.PNG
  teaser: assets/img/hanger_render.PNG

toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars

---

This project uses Fusion generative design to create a lightweight electric skateboard truck hanger with an integrated motor mount for a Flipsky 6374 brushless motor (8 Nm of torque). A normal truck needs a hanger, an axle and a separate motor bracket. Here the solver is asked to merge all three into a single part that carries the rider, the carving loads and the belt-driven motor torque. I ran the study in two powder bed fusion metals, AlSi10Mg aluminum and 17-4 PH stainless steel, and printed one nylon pSLS prototype to check fit, clearance and assembly.

# CAD Models

## 17-4 PH Stainless Steel (standalone)

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfa29f2204e4b4f8a9?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0" style="max-width:100%;"></iframe>

## AlSi10Mg Aluminum (in the full truck assembly)

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd3c34379eb5ae8c9?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0" style="max-width:100%;"></iframe>

# Assembly Render

<figure>
  <img src="{{ '/assets/img/hanger_render.PNG' | relative_url }}" alt="Render of the truck assembly with the generative design hanger and motor mount" style="max-width:100%;">
  <figcaption>Rendering of the completed truck assembly with the generative design hanger, motor, belt and wheels.</figcaption>
</figure>

# Study Setup

## Preserve and Obstacle Geometry

Before running the study I defined what the solver must keep and what it must stay away from. Green is preserve geometry and red is obstacle geometry.

<figure>
  <img src="{{ '/assets/img/preserve_and_obstacle_geometry.png' | relative_url }}" alt="Generative design workspace showing preserve geometry in green and obstacle geometry in red" style="max-width:100%;">
  <figcaption>Preserve (green) and obstacle (red) geometry in the generative design workspace.</figcaption>
</figure>

**Preserve geometry**
- **Axle ends:** the bearing seats keep their diameter and spacing, so the wheels still fit.
- **Pivot nose:** the interface that sits in the pivot cup.
- **Kingpin / bushing seat:** a flat ring so the bushings sit correctly.
- **Motor plate hole liners:** thin rings around the four mounting slots and the shaft clearance hole, so their size, shape and location do not change. The rest of the plate is free to be reshaped.

**Obstacle geometry**
- The wheels and bearings, the motor body, and the pulley and timing belt envelope, so the belt can rotate freely without touching the hanger.
- The baseplate, pivot cup, kingpin and bushing hardware, so the hanger can be installed and can turn.

**Structural constraints.** The pivot nose and the kingpin seat ring are fixed supports. In reality these are compliant (a pivot cup and TPU bushings), but generative design needs stationary geometry to push loads into. Following the assignment, no constraints were placed on the axle ends or the motor plate, so those regions respond freely to the applied loads.

**Study settings.** Objective: minimize mass. Minimum safety factor: 2. Manufacturing method: Unrestricted. Materials: AlSi10Mg and 17-4 PH stainless steel.

## Loads

| Name | Magnitude | Location | Short rationale |
|---|---|---|---|
| Gravity | 9.807 m/s², pointing down | Entire part | Includes the self-weight of the hanger. |
| Motor weight | 1.75 N per face × 20 faces = **35 N**, −Z | The 20 faces of the motor plate hole liners | The motor hangs off the plate and loads it vertically, especially over bumps. |
| Motor torque | 400 N·mm per face × 20 faces = **8,000 N·mm (8 N·m)** | The same 20 faces, moment axis set by angles (X 90°, Y 0°, Z 0°) | The Flipsky 6374's 8 N·m torque must be reacted by the plate, which is what forces the solver to connect the mount to the axle. |
| Rider vertical load | 125 N per face × 2 = **250 N**, −Z | Both axle ends | Rider weight carried through the wheels into the axle. |
| Longitudinal (drive / braking) load | 210 N per face × 2 = **420 N**, −Y | Both axle ends | Push at the wheels during acceleration, braking and traction, along the direction of travel. |
| Lateral (carving) load | 450 N per face × 2 = **900 N**, +X | Both axle ends | Sideways force at the wheels during carving and turning. It bends the axle and twists the hanger toward the pivot. |
| Fixed supports | Fixed | Pivot nose and kingpin seat ring | Where loads transfer back into the truck. |

All force and moment loads use "per entity" so the totals above are the sum over the selected faces.

# Results

The 17-4 PH stainless steel result is listed below. The AlSi10Mg values are filled in from the aluminum study.

| Property | 17-4 PH Stainless Steel | AlSi10Mg Aluminum |
|---|---|---|
| Manufacturing method | Unrestricted | Unrestricted |
| Volume (mm³) | 54,838 | TBD |
| Mass (kg) | 0.428 | TBD |
| Max von Mises stress (MPa) | 44.4 | TBD |
| Safety factor limit | 2 | 2 |
| Min safety factor | 13.5 | TBD |
| Max displacement (mm) | 0.124 | TBD |

# Prototype

I printed the design in nylon on the pSLS printer. The nylon part is for fit and assembly checks only, not structural performance.

<figure>
  <img src="{{ '/assets/img/hanger_print_alone.jpeg' | relative_url }}" alt="Nylon pSLS printed generative design hanger" style="max-width:100%;">
  <figcaption>The nylon pSLS printed hanger on its own.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/hanger_print_mounted.jpeg' | relative_url }}" alt="Nylon pSLS printed hanger mounted on the baseplate of the longboard deck" style="max-width:100%;">
  <figcaption>The printed hanger installed on the truck baseplate and deck.</figcaption>
</figure>

# Clearance and Motion Tests

## Turning

<video controls muted loop playsinline width="640" style="max-width:100%;">
  <source src="{{ '/assets/video/turning_video.mp4' | relative_url }}" type="video/mp4">
  <source src="{{ '/assets/video/turning_video.MOV' | relative_url }}" type="video/quicktime">
  Your browser does not support the video tag.
</video>

The truck turns about the pivot and kingpin with enough clearance around the pivot point.

## Motor, Pulley, Belt and Wheels

<video controls muted loop playsinline width="640" style="max-width:100%;">
  <source src="{{ '/assets/video/pulley_video.mp4' | relative_url }}" type="video/mp4">
  <source src="{{ '/assets/video/pulley_video.mov' | relative_url }}" type="video/quicktime">
  Your browser does not support the video tag.
</video>

Turning the motor pulley by hand drives the timing belt, the wheel pulley and the wheel, with the belt and pulleys rotating freely without contacting the hanger.

# Discussion

## Powder Bed Fusion and Generative Design

Generative design and powder bed fusion (PBF) solve each other's problems. A generative solver puts material only where load needs to travel, so its output is full of tapered struts, merged features and internal voids that milling, casting or forging struggle to make. PBF builds a part layer by layer inside a bed of supporting powder, so geometric complexity adds little cost and features that used to be separate parts can be built as one. Generative design supplies the geometry that uses that freedom, and PBF is the process that can actually make it. Aerospace and automotive care most because mass drives fuel burn, payload and EV range, and because fewer parts means fewer joints, fasteners and inspection points.

A commercial-scale example is the large turbine center frame developed by GE Aerospace, Autodesk, Hamburg University of Technology, Fraunhofer IAPT and other partners. The frame is nearly one meter in diameter, was optimized with generative design, and was printed in Inconel 718 on GE Additive's ATLAS, the largest laser powder bed fusion system available. According to the published study, the redesign cut weight by 34%, cut pressure loss in the manifold by 91%, and consolidated more than 100 parts into one assembly ([Herzog et al., AIAA SciTech 2024](https://www.research.autodesk.com/publications/optimization-of-large-scale-aeroengine-parts-produced-by-additive-manufacturing/)). It is a demonstrator rather than a flight part, but the logic matches my hanger, where the hanger, axle and motor mount become one component and the separate motor bracket disappears.

## Load Cases

Generative design is only as good as its load cases. The solver grows material wherever force needs to flow, so a missing load means missing structure, and an inflated load means a heavy part that is simply wrong. I chose loads by starting from quantities with a physical meaning and converting them into Fusion inputs. The drive torque comes from the Flipsky 6374's 8 N·m rating, applied as 400 N·mm on each of 20 motor plate faces. The motor weight of 35 N is spread as 1.75 N over the same faces. The rider's vertical load is 125 N on each axle end, the longitudinal drive and braking load is 210 N on each axle end, and the lateral carving load is 450 N on each axle end. Gravity covers self-weight. Because "per entity" multiplies a value across every selected face, checking that the totals match the intended physical load was the most error-prone step.

To improve the process, I would split the loads into separate cases such as a hard carve, hard braking and a bump landing, so they stop stacking into one worst-case combination. I would model the belt tension explicitly, since it is what ties the motor plate to the axle. I would also replace my estimates with measured or simulated rider data, and check that the load totals are physically consistent with each other.

## AlSi10Mg vs. 17-4 PH

The 17-4 PH result has a volume of 54,838 mm³ and a mass of 0.428 kg. Its peak von Mises stress is 44.4 MPa, its minimum safety factor is 13.5 against the required 2, and its maximum displacement is only 0.124 mm. A safety factor that high means the part is not strength-limited. The mass is set by the preserve geometry (axle ends, pivot nose, kingpin seat and motor plate liners), the stiffness the solver keeps, and connectivity, not by stress. Steel has roughly three times the density of aluminum (about 7.8 vs. 2.7 g/cm³) and about three times the stiffness (roughly 190 vs. 70 GPa), so the two materials pull the optimization in different directions: steel can use thinner members for the same stiffness but pays heavily for every cubic millimeter, while aluminum needs more material to resist deflection but each millimeter weighs far less. **[Add one or two sentences comparing the aluminum result to the steel values above: mass, safety factor and how the load paths differ.]**

## Critique of Generative Design

Generative design is most useful for exploring load paths a human would not draw and for consolidating assemblies. The motor mount blending into the axle is exactly that. It is also fast once the problem is defined. Its drawbacks are real, though. The result is only as good as the setup: preserve and obstacle geometry took more effort than the study itself, and a small mistake in a load or a unit changes the part completely. The physics is simplified, since static linear loads and fixed supports ignore fatigue, impact, compliant bushings and manufacturing residual stress. Raw results are organic and often need cleanup, and a safety factor of 13.5 against a target of 2 shows that the output also reflects constraints and feature-size limits, not only strength. It is also not a guarantee that the part can be made or inspected economically.

It is most valuable for low-volume, high-value, weight-critical parts that can be additively manufactured, such as aerospace brackets and engine structures, motorsport and EV components, medical implants, and anything where several parts can become one. It is much less useful for high-volume cast or stamped parts, where tooling cost dominates and the freedom of the geometry cannot be exploited.

# Limitations and Next Steps

If I continued, I would split the loads into separate cases, add explicit belt tension, and validate the metal designs with a separate FEA check. I would also print the design in a metal PBF process to test the real part, rather than only checking fit with nylon.
