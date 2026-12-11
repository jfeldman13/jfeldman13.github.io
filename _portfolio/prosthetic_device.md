---
title: "Ultrasound Probe Prosthetic"
excerpt: "A multimaterial prosthetic, made from a rigid pSLS shell and a flexible TPU holder, that lets an ER nurse with no fingers hold both slim and large ultrasound probes."
header:
  image: assets/img/prosthetic_in_use.jpeg
  teaser: assets/img/prosthetic_in_use.jpeg

toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars

---

This project is a custom prosthetic that holds an ultrasound probe for Ellie, a nurse at Vanderbilt University Medical Center. Ellie has a wrist and metacarpals but no fingers, so she has a small nub instead of a grip. The device uses a rigid pSLS shell and a flexible TPU holder to keep both a slim and a large probe secure in her palm.

# CAD Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd9135ac7b0aae5c3?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0" style="max-width:100%;"></iframe>

# Ellie's Need

Ellie uses ultrasound machines daily, but she cannot grip a probe the way most people do. Her current solution is tape, which has two problems. The probe shifts over time and whenever she applies pressure, and the tape looks makeshift, so Ellie joked that she has to reassure patients she knows what she is doing.

From our discussion with Ellie, the design had to meet a few criteria:
- Fit both the slim and the large probe.
- Keep the probe close to her palm, ideally with one degree of freedom, since she has significant wrist mobility.
- Hold the probe securely under pressure, and look professional.
- Stand up to germicidal wipes and be suitable for skin contact.

# Top-Down Modeling

I used top-down modeling in Fusion. I started by importing the 3D scan of Ellie's hand and arm into the model, then brought in the slim and large probes with their handles overlapping near her palm. Each part of the prosthetic was modeled as its own component, and the scan and probes drove their geometry.

Standard joints positioned separately modeled components, while as-built joints tied together parts already in position, including the probes and Ellie's hand. This let me test how every component related to the others and work on one without breaking the rest.

Two components were modeled in context:
- **TPU holder:** an elliptical shape sized to the probe dimensions, so each probe is held snugly. It has a dovetail on its exterior.
- **Rigid shell:** it follows the scan of Ellie's arm, spanning down part of her forearm, with a dovetail pocket for the TPU holder and two slots on each side for silicone wristbands.

# Design Decisions

Using TPU for the holder was the key choice. Its flexibility lets the probe slot in and out easily, and it is still tight enough to stay put during use. The dovetail on the TPU locks into the rigid part, so the two behave as one piece without any hardware.

The rigid part was originally printed in ABS on an FFF printer. I changed to pSLS because it was more accurate and avoided printing errors such as zits. The wristbands were also an iteration: I planned to use one band, but adding a second provided significantly more stability.

<figure>
  <img src="{{ '/assets/img/prosthetic_iterations.jpeg' | relative_url }}" alt="Iterations of the prosthetic" style="max-width:100%;">
  <figcaption>Iterations of the rigid pSLS part with the black TPU holder seated inside, showing the dovetail connection and wristband slots.</figcaption>
</figure>

# Material Choice

The rigid shell is pSLS (nylon powder), which is durable and more accurate than my FFF prints. TPU holds the probe, and the silicone wristbands are what touch Ellie's arm. Nylon and TPU are generally resistant to the isopropyl alcohol and quaternary ammonium compounds in germicidal wipes, so the prosthetic should be wipeable between patients. As a prototype, it has not been tested for long-term chemical exposure or certified as biocompatible, and a production version would need both.

# Testing

<figure>
  <img src="{{ '/assets/img/prosthetic_in_use.jpeg' | relative_url }}" alt="Prosthetic worn on a forearm with silicone wristbands" style="max-width:100%;">
  <figcaption>The prosthetic strapped on with both silicone wristbands, holding a probe against the palm.</figcaption>
</figure>

I tested the prosthetic with Ellie. As intended, it stayed secure in her palm, and the probe could be switched in and out of the holder and stayed in tightly during use.

Ellie also gave feedback. She said she would hold the prosthetic in a different orientation than I designed for, which made scanning more difficult. Because of her wrist flexibility, she would also have liked another degree of freedom in the probe's movement.

# Limitations and Next Steps

If I continued this project, I would reduce the surface-area contact between the pSLS part and the TPU part to allow for more flexibility. I would then add a pivot in the TPU part using ball bearings or magnets, two concepts that were Ellie's favorites in other prototypes. This would allow more rotation of the probe, with set positions so that each direction is secure and can be locked in. I would also rethink the default orientation of the holder based on how Ellie actually holds it.
