---
title: "Enhanced Pinched Flow Fractionation Device"
excerpt: "A resin-printed mold, PDMS-cast microfluidic chip that sorts 53-63 μm and 125-150 μm particles into separate outlets using enhanced pinched flow fractionation (EPFF)."
header:
  image: assets/img/ufluidic_original_design.jpeg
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

<!-- WRITE IN YOUR OWN WORDS: 2-3 sentence overview of the project. Mention PFF, EPFF, resin printing, and that you built two iterations. -->
*[Short project overview goes here.]*

<!-- Replace VIDEO_ID with your YouTube video ID -->
<iframe width="640" height="360" src="https://www.youtube.com/embed/VIDEO_ID" title="Device working" frameborder="0" allowfullscreen style="max-width:100%;"></iframe>

# Introduction

## What is Pinched Flow Fractionation?

<!-- WRITE: What is PFF, how it works (pinch segment aligns particles to one wall, broadening segment amplifies position by size), and how EPFF's snake-like divider (sink + enhancing path) further separates particles. Keep paragraphs to 3-4 sentences. -->
*[Your explanation of PFF here.]*

The original relationship for particle position in the broadening segment is:

$$ y_{PFF} = \left(w_p - \frac{D}{2}\right)\frac{w_b}{w_p} $$

*[Briefly explain the variables.]*

## How does enhanced PFF separate further?

<!-- WRITE: explain the sink/enhancing segments and the equation below. -->

$$ y_{EPFF} = \left(\frac{R_E}{R_S} + 1\right)\frac{d_E}{w_p} r_p $$

*[Explain R_E, R_S, d_E, and why maximizing R_E/R_S increases separation.]*

## Application

<!-- WRITE: ONE specific application of sorting small particles, and why PFF beats traditional methods (e.g. filters) for it. Needs at least one hyperlinked primary literature citation. -->
*[Application and benefits here.]* ([Citation](PASTE_LINK_HERE))

Foundational papers for this project:
- [Yamada, Nakashima & Seki (2004), *Anal. Chem.* 76, 5465 - original PFF](https://doi.org/10.1021/ac049863r)
- [Vig & Kristensen (2008), *Appl. Phys. Lett.* 93, 203507 - enhanced PFF](https://doi.org/10.1063/1.3028652)

# Design

## Critical Dimensions

The device had to separate two particle populations (53-63 μm and 125-150 μm) and sit on a 25 mm x 75 mm slide footprint. The sketch below shows the final layout, including the inlets, the pinch, the broadening section, the snake divider, and the three outlets.

<img src="{{ '/assets/img/uFluidic_Sketch.png' | relative_url }}" alt="Fusion sketch of the PFF device" style="max-width:100%;">

All dimensions were parameterized in Fusion so that the particle positions from Eq. 1 drove the geometry.

<img src="{{ '/assets/img/uFluidic_parameters.png' | relative_url }}" alt="Fusion user parameters" style="max-width:100%;">

| Parameter | Value | Notes |
|---|---|---|
| Small particle diameter | 0.053 - 0.063 mm (avg 0.058) | Target range 1 |
| Large particle diameter | 0.125 - 0.150 mm (avg 0.138) | Target range 2 |
| Channel height | 0.30 mm | Above the 100 μm printer minimum |
| Pinch width (w<sub>p</sub>) | 0.60 mm | 2:1 width to height |
| Pinch length | 3 mm | |
| Broad width (w<sub>b</sub>) | 19 mm | about 63:1 width to height |
| Small particle position (y<sub>PFF</sub>) | 18.08 mm | From Eq. 1 |
| Large particle position (y<sub>PFF</sub>) | 16.82 mm | From Eq. 1 |
| Predicted gap between populations | about 1.26 mm | Idealized; real gap is smaller |
| Wide enhancing segment width | 9.5 mm | `width_wide` |
| Wide enhancing segment length | 12 mm | `length_wide` |
| Narrow enhancing segment length | 4 mm | `length_narrow` |

## Outlet Boundaries and Snake Placement

<!-- WRITE: How YOU decided where to put the small/large/buffer outlet boundaries and the snake entrance. Use the numbers above (y positions, 1.26 mm gap), the resistance equation, and the 5-10 mm rule for the snake entrance distance from the pinch. -->
*[Your reasoning here.]*

## Iteration 1 vs. Iteration 2

I built two versions of the chip. The second added a small piece in the middle of the broadening section, just before the snake entrance (visible in the sketch above).

<img src="{{ '/assets/img/ufluidic_original_design.jpeg' | relative_url }}" alt="First iteration of the device" style="max-width:100%;">

<!-- WRITE: describe what the added piece is and why you added it. -->
*[Describe the change.]*

# Instructions

<!-- WRITE: brief ordered list of the most important steps. Suggested skeleton below; rewrite in your own words and trim. -->

1. *Design the mold in Fusion with parameterized dimensions.*
2. *Print the mold on the Form 4 (bottom face flat to the vat).*
3. *Wash in IPA, dry, surface cure, remove supports.*
4. *Cast PDMS (10:1) and cure.*
5. *Plasma treat the PDMS and a glass slide, then bond.*
6. *Connect tubing and syringe pumps, then test.*

## Mold

<img src="{{ '/assets/img/uFluidic_mold.jpeg' | relative_url }}" alt="Resin printed mold" style="max-width:100%;">

## Casting

<img src="{{ '/assets/img/uFluidic_casting.jpeg' | relative_url }}" alt="Cast PDMS device" style="max-width:100%;">

## Plasma Treating

<img src="{{ '/assets/img/uFluidic_Plasma-Treating-Image.jpg' | relative_url }}" alt="Plasma treating the PDMS device and glass slide" style="max-width:100%;">

## Testing Setup

Three syringe pumps pull fluid out of the three outlets at set rates, while separate pumps drive the particle and buffer inlets.

<img src="{{ '/assets/img/uFluidic_setup.jpeg' | relative_url }}" alt="Testing setup with syringe pumps and microscope" style="max-width:100%;">

# Results

<!-- WRITE: your results for each iteration. Add the flow rates you used. -->

**Iteration 1 (no middle piece):** the large (red) particles sorted well, but the small (green) particles also traveled down with the large ones.

**Iteration 2 (with middle piece):** both sizes entered their intended outlets. This was one of the few successful devices in the class.

## Why did the second iteration work?

<!-- WRITE: your explanation. See the notes in the chat for hypotheses to evaluate. -->
*[Your explanation here.]*

# Discussion

## Why resin printing?

*[Your answer here.]*

## Scaling to a wider range of particle sizes

*[Your answer here.]*

## What sets the lower limit on particle size?

<!-- Hint: printer pixel size (50 μm) / surface roughness, pinch width, diffusion, etc. Write in your own words. -->
*[Your answer here.]*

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
