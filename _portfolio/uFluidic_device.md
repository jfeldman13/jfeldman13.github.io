---
title: "MicroFluidic Device"
excerpt: "A resin-printed mold that sorts 53-63 μm and 125-150 μm particles into separate outlets using pinched and laminar flow."
header:
  image: assets/img/ufluidic_original_design-h.jpeg
  teaser: assets/img/uFluidic_casting-h.jpeg

toc: true
toc_label: "Table of Contents"
toc_sticky: true
toc_icon: bars

feature_row:
  - image_path: assets/img/uFluidic_mold-h.jpeg
    alt: "Resin printed mold"
    excerpt: "The Form 4 resin-printed mold. Anything solid on the mold becomes a void in the PDMS."
  - image_path: assets/img/uFluidic_casting-h.jpeg
    alt: "Cast PDMS device"
    excerpt: "The cast PDMS device, ready to be plasma bonded to a glass slide."

---

<video autoplay loop muted playsinline controls style="max-width:100%;">
  <source src="{{ '/assets/img/uFluidic_video.mp4' | relative_url }}" type="video/mp4">
</video>

This project uses a resin-printed mold and PDMS casting to make a microfluidic device that sorts particles by size. I built two iterations, and the second one successfully sent both particle sizes to their own outlets.

# Introduction

Pinched flow fractionation (PFF) sorts particles using only laminar flow. Particles enter a narrow pinch segment, and a second buffer stream pushes them all against one wall regardless of size. When the channel suddenly widens, the streamlines spread apart, and each particle follows the streamline its center sits on. Larger particles have centers farther from the wall, so they end up farther across the broad section.

Enhanced PFF adds a snake-like divider in the broadening section. This creates a path that removes most of the buffer and an enhancing path that captures only the thin, particle-containing sheet. When this component is widened, the spacing between particle sizes grows by a factor of (R<sub>E</sub>/R<sub>S</sub> + 1)(d<sub>E</sub>/w<sub>b</sub>), resulting in significantly better separation.

One way microfluidic devices can by utilized is by measuring how quickly [red blood cells move through narrow channels](https://pmc.ncbi.nlm.nih.gov/articles/PMC8700079/)). Differences in cell speed can reveal changes linked to oxidative damage and can be compared with standard blood test results. This approach can help assess microcirculation and investigate potential risks, such as treatment-related side effects.

# Design

The chip sorts particles of 53-63 μm and 125-150 μm. The pinch and channels are both 0.6 mm wide, while the broad section is 19 mm wide. The sketch shows the layout from the two inlets on the left to the three outlets on the right, and the parameters below it determine many of the dimensions.

<figure>
  <img src="{{ '/assets/img/uFluidic_Sketch.png' | relative_url }}" alt="Fusion sketch of the PFF device" style="max-width:100%;">
  <figcaption>Fusion sketch: inlets (left), pinch and broadening section, snake divider, and the three outlets (right).</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/uFluidic_parameters.png' | relative_url }}" alt="Fusion user parameters" style="max-width:100%;">
  <figcaption>Fusion parameters. The particle positions from the PFF equation are calculated directly from the pinch and broad widths.</figcaption>
</figure>

I placed the outlet boundaries using the PFF equation. Small particles land about 16.3 mm from the bottom wall and large ones about 12.3 mm. Since the equation overestimates real positions, the outlets are pulled with syringe pumps, instead of relying solely on channel resistance. The snake entrance sits several millimeters downstream of the pinch, so the streamlines can spread first, and its narrow entrance catches all the particles.

I experimented with two iterations of device design:

**Iteration 1** had no extra features before the snake. It sorted the large (red) particles well, but the small (green) particles traveled down with them.

<figure>
  <img src="{{ '/assets/img/ufluidic_original_design-h.jpeg' | relative_url }}" alt="First iteration of the device" style="max-width:100%;">
  <figcaption>Iteration 1: the snake divider with no added piece before its entrance.</figcaption>
</figure>

**Iteration 2** added a small angled piece just before the snake entrance, and both sizes reached their correct outlets. My best explanation is that the ideal equation overestimates how far particles sit from the wall, so in the first design the small particles' real streamlines were closer to the large ones than predicted. The added piece could have helped to hold the flow steady and aligned to the snake entrance, so the small particles were not lost by sinking. (You can scroll back to the top of this page to watch Iteration 2 in action!)

<figure>
  <img src="{{ '/assets/img/uFluidic_casting-h.jpeg' | relative_url }}" alt="First iteration of the device" style="max-width:100%;">
  <figcaption>Iteration 2: the snake divider with an angled piece before its entrance.</figcaption>
</figure>

# Instructions

Here are some important steps to creating a uFluidic device with Resin printing:

**1. Model the mold in Fusion.** I used parameterized dimensions, 1 mm diameter posts for the inlets and outlets, and a 3 mm border with no features for bonding.

**2. Print and post-process the mold.** The mold prints on the Form 4 with its bottom face parallel to the tank, so the bonding surface is flat. I washed it in IPA for under 15 minutes, dried it upside down for 30 minutes, and surface cured it for 60 seconds without heat.

<figure>
  <img src="{{ '/assets/img/uFluidic_mold-h.jpeg' | relative_url }}" alt="Resin printed mold" style="max-width:100%;">
  <figcaption>The finished mold. The raised channels and posts become voids in the PDMS.</figcaption>
</figure>

**3. Cast the PDMS.** Pour 10:1 PDMS over the mold and cure it at 55°C overnight, then peel it off.

<figure>
  <img src="{{ '/assets/img/uFluidic_casting-h.jpeg' | relative_url }}" alt="Cast PDMS device" style="max-width:100%;">
  <figcaption>The cast PDMS device with its inlet and outlet holes, ready for bonding.</figcaption>
</figure>

**4. Plasma bond to glass.** Both the PDMS and the extra-wide glass slide are plasma treated, then pressed together to seal the channels.

<figure>
  <img src="{{ '/assets/img/uFluidic_Plasma-Treating-Image.jpg' | relative_url }}" alt="Plasma treating the PDMS device and glass slide" style="max-width:100%;">
  <figcaption>The PDMS device and glass slide inside the plasma chamber.</figcaption>
</figure>

**5. Connect and test.** Three syringe pumps pull from the outlets at set rates while separate pumps feed the particle and buffer inlets, and a USB microscope allows us to watch the particles as they separate.

<figure>
  <img src="{{ '/assets/img/uFluidic_setup.jpeg' | relative_url }}" alt="Testing setup with syringe pumps and microscope" style="max-width:100%;">
  <figcaption>Testing setup: outlet syringe pumps (right), the bonded chip on the microscope stage, and the live view on the monitor.</figcaption>
</figure>

# Comments

I think resin printing is a great additive manufacturing technique for this project because it is fast and extremely precise with small geometries. I could print, and test iterations easily and was able to build two iterations simultaneously. The Form 4's 50 μm pixel size is fine for channels of 0.6 mm.

If there was a wider range of particle sizes, I would add more outlets and a wider broad section to spread out the size ranges. I would consider the need for additional pinch points, to ensure that laminar flow is consistent throughout. In theory, each particle should fall to its respective outlet if done properly. 

The printer's 50 μm resolution and the surface roughness of the channels limit the smallest usable particle. Particles must also be large relative to the pinch width to align properly against the wall. A pinch that is too narrow can clog. Even in my first iteration, it seemed as if some of the green particles were clumping in the tight space, affecting the movement of the particles.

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

figure { margin: 1.5em 0; }
figcaption { font-size: 0.85em; text-align: center; font-style: italic; }
</style>

{% include feature_row type="half" %}
