---
title: "Skateboard Truck and Mount with Generative Design"
excerpt: "A generative design skateboard truck, connecting the hanger and motor mount, with aluminum and stainless steel iterations."
header:
  image: assets/img/hanger_render.PNG
  teaser: assets/img/hanger_render.PNG

toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars

---

This project uses Fusion's generative design to create a lightweight electric skateboard truck hanger with an integrated motor mount for a Flipsky 6374 motor. A normal truck needs a hanger, an axle, and a separate motor bracket. This project utilizes the genrative design solver to merge all three into a single part that carries the rider, the carving loads, and the belt-driven motor torque. I ran the study in two fusion metals, AlSi10Mg aluminum and 17-4 PH stainless steel, and printed one nylon pSLS prototype to check fit, clearance and assembly.

# CAD Models
## 17-4 PH Stainless Steel (standalone)

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfa29f2204e4b4f8a9?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0" style="max-width:100%;"></iframe>

## AlSi10Mg Aluminum (in the full truck assembly)

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd3c34379eb5ae8c9?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0" style="max-width:100%;"></iframe>


# Generative Design Setup

## Preserve and Obstacle Geometry
Before running the study I defined what the solver must keep and what it must stay away from. Green is preserve geometry and red is obstacle geometry.

<figure>
  <img src="{{ '/assets/img/preserve_and_obstacle_geometry.png' | relative_url }}" alt="Generative design workspace showing preserve geometry in green and obstacle geometry in red" style="max-width:100%;">
  <figcaption>Preserve (green) and obstacle (red) geometry in the generative design workspace.</figcaption>
</figure>

**Preserve geometry included:**
- Axle ends: by maintaining their diameter and spacing, the wheels still fit.
- Pivot nose: the part that sits in the pivot cup and aids with turning motions.
- Kingpin / bushing seat: a flat ring so the hanger sits correctly in the middle.
- Motor plate hole liners: thin rings around the four mounting slots and the shaft clearance hole, so their size, shape and location do not change. The rest of the plate is free to be removed.

**Obstacle geometry included:**
- The wheels and bearings, the motor body, and the pulley and timing belt envelope, so the belt can rotate freely without touching the hanger.
- The baseplate, pivot cup, kingpin and bushing hardware, so the hanger can be installed and can turn.
All these obstacles ensure that the generated part will not intrude on other necessary parts of the board.

## Structural Constraints
The pivot nose and the kingpin seat ring are fixed supports. Generative design needs stationary geometry to push loads into. No constraints were placed on the axle ends or the motor plate, so those regions respond freely to the applied loads.

## Study settings
Objective: minimize mass 
Minimum safety factor: 2
Manufacturing method: Unrestricted 
Materials: AlSi10Mg and 17-4 PH stainless steel

## Loads

| Name | Magnitude | Location | Short rationale |
|---|---|---|---|
| Gravity | 9.807 m/s², pointing down | Entire part | Universal force which affects the entire part. |
| Motor weight | 1.75 N per face × 20 faces = 35 N, −Z | The 20 faces inside the motor plate hole liners | The motor hangs off the plate and pushes a downward load on the plate, especially over bumps. |
| Motor torque | 400 N·mm per face × 20 faces = 8,000 N·mm | The same 20 faces, in a motion counter to the screw. | The 8,000 N·mm torque must be withstood by the plate, which additionally connects to the the axle. |
| Rider vertical load | 125 N per face × 2 = 250 N, −Z | Both axle ends | Rider weight carried through the wheels into the axle. |
| Longitudinal (drive / braking) load | 210 N per face × 2 = 420 N, −Y | Both axle ends | Push at the wheels during acceleration, braking and traction, along the direction of travel. |
| Lateral (carving) load | 450 N per face × 2 = 900 N, +X | Both axle ends | Sideways force at the wheels during carving and turning. |

All force and moment loads are "per entity," meaning that the totals above divded over the selected faces each load is placed upon.

# Results

For evaluation of generative design parts, here are some statistics from the the 17-4 PH stainless steel generated part, which are taken from the generative design "explore" workspace:

| Property | 17-4 PH Stainless Steel |
|---|---|
| Manufacturing method | Unrestricted |
| Volume (mm³) | 54,838 |
| Mass (kg) | 0.428 |
| Max von Mises stress (MPa) | 44.4 |
| Safety factor limit | 2 |
| Min safety factor | 13.5 |
| Max displacement (mm) | 0.124 |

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
  <source src="{{ 'assets/img/turning_video.MOV' | relative_url }}" type="video/quicktime">
  Your browser does not support the video tag.
</video>

The truck turns about the pivot and kingpin with enough clearance around the pivot point.

## Motor, Pulley, Belt and Wheels

<video controls muted loop playsinline width="640" style="max-width:100%;">
  <source src="{{ '/assets/video/pulley_video.mp4' | relative_url }}" type="video/mp4">
  <source src="{{ 'assets/img/pulley_video.mov' | relative_url }}" type="video/quicktime">
  Your browser does not support the video tag.
</video>

Turning the motor pulley (by hand as an example) drives the belt, the wheel pulley, and the wheel, with the belt and pulleys rotating freely without contacting the hanger.

# Discussion

Here is an analysis on generative design and the creation of the parts.

## Powder Bed Fusion and Generative Design

I believe generative design and powder bed fusion (PBF) complement each other well. A generative solver puts material only where load needs to travel, so its output is full of minimalist shapes, merged features, and internal voids that other processes may be more inefficient in. PBF builds a part layer by layer inside a bed of supporting powder, so geometric complexity adds little cost, and features that used to be separate parts can be built as one. Generative design supplies the geometry that uses that freedom, and PBF is the process actually makes it. Aerospace and automotive industries should care most because larger mass burns more fuel, and fewer parts means fewer joints, and inspection points.

A commercial-scale example is the large turbine center frame developed by GE Aerospace and Autodesk themselves, and other partners. The frame is nearly one meter in diameter, was optimized with generative design, and was printed in Inconel 718 on GE Additive's ATLAS, the largest laser powder bed fusion system available. According to the published study, the redesign cut weight by 34%, cut pressure loss in the manifold by 91%, and consolidated more than 100 parts into one assembly ([Herzog et al., AIAA SciTech 2024](https://www.research.autodesk.com/publications/optimization-of-large-scale-aeroengine-parts-produced-by-additive-manufacturing/)). It is a demonstration rather than a real flight part, but the logic is similar to the intention behind my hanger, where the hanger, axle, and motor mount become one component and the separate motor bracket disappears.

## Load Cases

Generative design relies heavily on the successful application of load cases. The solver grows material wherever force needs to flow, so a missing load means missing structure, and an inflated load means a heavy part that is unnecessary or harmful. I chose loads by identifying the strongest forces that the part would need to withstand, such as torch and body weight. I then incorporated AI assistance to determine the appropriate magnatude of these forces. When multiple faces are selected for a force, the magnitude of the force is divided among them. For instance, the drive torque comes from the Flipsky 6374's 8 N·m rating, applied as 400 N·mm on each of 20 motor plate faces. The motor weight of 35 N is spread as 1.75 N over the same faces. Because "per entity" multiplies a value across every selected face, checking that the totals match the intended physical load was a key error-avoiding step.

To improve the process, I can split the loads into more specific cases such as a hard carve, hard braking and a bump landing, so they stop stacking into one combination. I could also replace my estimates with measured or simulated rider data, and check that the load totals are physically consistent with each other.

## AlSi10Mg vs. 17-4 PH

The 17-4 PH result has a volume of 54,838 mm³ and a mass of 0.428 kg. Its peak von Mises stress is 44.4 MPa, its minimum safety factor is a high 13.5, and its maximum displacement is only 0.124 mm. A safety factor that high means the part is not limited by strength. The mass is set by the preserve geometry (axle ends, pivot nose, kingpin seat and motor plate liners). Steel has roughly three times the density of aluminum (about 7.8 vs. 2.7 g/cm³) and about three times the stiffness (roughly 190 vs. 70 GPa), so the two materials pull the optimization in different directions. That being said, I was particularly surprised by the fact that the two iterations did not appear very different. To me, this is a strong indication that while the material of the part is important, in generative design, the true pivotal decisions come from preserve and obstacle design, and load selections.

## Critique of Generative Design

Generative design is most useful for exploring load paths which a human cannot easily account for, and for consolidating assemblies, such as how the motor mount blends into the axle. It is also fast, once the problem is defined (which can be a very tedious process). The result is only as good as the setup. Preserve and obstacle geometry took significantly more effort than the study itself, and a small mistake in a load or a unit changes the part completely. My very first iteration, I dispersed the loads across the faces incorrectly, creating a very undesireable result. Raw results are often complex shapes and often need cleanup, which was not very necessary for a functional part like this project. However, for projects where aesthetics are important, the cleanup process can become a large drawback. It is also not a guarantee that the part can be made economically, since the final result is unknown until the study is over.

Generative design is most valuable for low-volume, weight-critical parts that can be additively manufactured, such as aerospace brackets and engine structures, motorsport and EV components, or anything where several parts can become one. It is much less useful for high-volume parts, where material cost is valued and the freedom of the geometry is not as great. 

Still, I would overall argue that generative design in not only useful in select circumstances, but a truly excellent way to spark the creative mind and approach modeling from a completely new perspective. I would recommend additive manufacturers become familiar with this way of thinking as a means of better understanding design. Especially as AI continues to grow, the capabilities of generative design may only build.

# Limitations and Next Steps

If I continued, I would split the loads into separate cases, potentially test loads with a real-life subject, and validate the metal designs with a physical prototype. Should I work with generative design in the future, I especially will prioritize preserve and obstacle geometry and loads as the driving characteristics which create the final product.
