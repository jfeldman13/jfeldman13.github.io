---
title: "Enhanced Pinched Flow Fractionation Device"
excerpt: "A resin-printed mold and PDMS-cast microfluidic chip that sorts 53-63 μm and 125-150 μm particles into separate outlets using enhanced pinched flow fractionation."
header:
  teaser: assets/img/uFluidic_casting.jpeg

toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars

feature_row:
  - image_path: assets/img/uFluidic_mold.jpeg
    alt: "Resin printed mold"
    excerpt: "The Form 4 resin-printed mold. Anything solid on the mold becomes a void in the PDMS."
  - image_path: assets/img/uFluidic_casting.jpeg
    alt: "Cast PDMS device"
    excerpt: "The cast PDMS device, ready to be plasma bonded to a glass slide."

---

<video autoplay loop muted playsinline controls style="max-width:100%;">
  <source src="{{ '/assets/img/uFluidic_video.mp4' | relative_url }}" type="video/mp4">
</video>

This project uses a resin-printed mold and PDMS casting to make a microfluidic chip that sorts particles by size. I built two iterations, and the second one successfully sent both particle sizes to their own outlets.

# Introduction

Pinched flow fractionation (PFF) sorts particles using only laminar flow. Particles enter a narrow pinch segment, and a second buffer stream pushes them all against one wall regardless of size. When the channel suddenly widens, the streamlines spread apart, and each particle follows the streamline its center sits on. Larger particles have centers farther from the wall, so they end up farther across the broad section: [y = (w<sub>p</sub> − D/2)(w<sub>b</sub>/w<sub>p</sub>)](https://doi.org/10.1021/ac049863r).

Enhanced PFF (EPFF) adds a snake-like divider in the broadening section. This creates a sink path that removes most of the particle-free buffer and an enhancing path that captures only the thin, particle-containing sheet and expands it. Because only that sheet is widened, the spacing between particle sizes grows by a factor of (R<sub>E</sub>/R<sub>S</sub> + 1)(d<sub>E</sub>/w<sub>b</sub>), and [Vig and Kristensen](https://doi.org/10.1063/1.3028652) measured up to 70% better separation.

One application is separating red blood cells from whole blood. Unlike filters, PFF has no membrane to clog and needs no external force field, and the process is continuous (see the [original PFF paper](https://doi.org/10.1021/ac049863r) and the blood-separation work cited in [Vig and Kristensen](https://doi.org/10.1063/1.3028652)).

# Design

The chip sorts particles of 53-63 μm and 125-150 μm. The pinch is 0.6 mm wide and the channels are 0.3 mm tall, a 2:1 ratio. The broad section is 19 mm wide, about 63:1. The sketch and Fusion parameters are shown below.

<img src="{{ '/assets/img/uFluidic_Sketch.png' | relative_url }}" alt="Fusion sketch of the PFF device" style="max-width:100%;">

<img src="{{ '/assets/img/uFluidic_parameters.png' | relative_url }}" alt="Fusion user parameters" style="max-width:100%;">

I placed the outlet boundaries using the PFF equation. Small particles land about 18.1 mm from the bottom wall and large ones about 16.8 mm, a gap of roughly 1.3 mm. Since the equation overestimates real positions, I set the boundaries with margin and pulled the outlets with syringe pumps instead of relying on channel resistance. The snake entrance sits several millimeters downstream of the pinch so the streamlines can spread first, and its narrow entrance is sized to catch the largest particles.

**Iteration 1** had no extra features before the snake. It sorted the large (red) particles well, but the small (green) particles traveled down with them.

<img src="{{ '/assets/img/ufluidic_original_design.jpeg' | relative_url }}" alt="First iteration of the device" style="max-width:100%;">

**Iteration 2** added a small angled piece just before the snake entrance, and both sizes reached their correct outlets. My best explanation is that the ideal equation overestimates how far particles sit from the wall, so in the first design the small particles' real streamlines were closer to the large ones than predicted. The added piece likely helped hold the particle sheet steady and aligned to the snake entrance, so the small particles were not lost to the sink.

# Instructions

1. Model the mold in Fusion with parameterized dimensions, 1 mm inlet/outlet posts, and a 3 mm bonding border.
2. Print the mold on the Form 4 with the bottom face parallel to the vat for a flat surface.
3. Wash in IPA for under 15 minutes, dry upside down for 30 minutes, then surface cure for 60 seconds without heat. Do not touch the inside of the mold.
4. Cast 10:1 PDMS and cure it at 55°C overnight.
5. Plasma treat the PDMS and a glass slide, then bond them.
6. Attach tubing and syringe pumps, then test.

<img src="{{ '/assets/img/uFluidic_mold.jpeg' | relative_url }}" alt="Resin printed mold" style="max-width:100%;">

<img src="{{ '/assets/img/uFluidic_casting.jpeg' | relative_url }}" alt="Cast PDMS device" style="max-width:100%;">

<img src="{{ '/assets/img/uFluidic_Plasma-Treating-Image.jpg' | relative_url }}" alt="Plasma treating the PDMS device and glass slide" style="max-width:100%;">

Three syringe pumps pull from the outlets at set rates while separate pumps feed the particle and buffer inlets.

<img src="{{ '/assets/img/uFluidic_setup.jpeg' | relative_url }}" alt="Testing setup with syringe pumps and microscope" style="max-width:100%;">

# Discussion

**Why resin printing?** It is fast, cheap, and needs no cleanroom. Unlike SU-8 photolithography, I could print, test, and reprint within days, which let me build two iterations. The Form 4's 50 μm pixel size is fine for channels of 0.3 mm or larger.

**Scaling to more particle sizes.** Adding more outlets and a wider broad section would spread out more size ranges. Devices could also be placed in series, or in parallel to increase throughput, as the original PFF paper suggests.

**Lower size limit.** The printer's 50 μm resolution and the surface roughness of the channels limit the smallest usable particle. Particles must also be large relative to the pinch width to align properly against the wall, and a pinch that is too narrow can clog.

<style>
.feature__wrapper .archive__item-teaser {
  height: 425px;
  overflow: hidden;
}

.feature__wrapper .archive__item-teaser img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}
</style>

{% include feature_row type="half" %}
