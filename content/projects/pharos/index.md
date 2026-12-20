---
title: "PHAROS"
summary: "Vision-based navigation for pinpoint landing on Mars, robust to illumination. ESA, 2026 to present."
weight: 5
showHero: false
---

<div class="project-header">
  <img src="pharos-logo.png" alt="PHAROS logo" width="110" height="110">
  <p class="project-subtitle">Precision Hazard Aware Map-Relative Navigation for Optical Landing Systems</p>
</div>

![PHAROS concept: entry, descent and landing on Mars with terrain relative navigation, visual odometry and MARCONI support, from entry to touchdown](featured.jpg)

**Role:** Work Package Manager and proposal co-author, University of Luxembourg (November 2026 to present)

## The project

PHAROS is an ESA activity, awarded under the Invitation to Tender *Vision Based Navigation Techniques for Mars Landers*. It develops a European vision-based navigation capability for pinpoint landing on Mars, providing autonomous, precise and hazard-aware localization throughout entry, descent and landing.

On Mars 2020, the Lander Vision System showed that terrain relative navigation, which registers descent images to an orbital map stored onboard, can reduce the position error from kilometres to a few tens of metres. PHAROS targets the next step:

- **Pinpoint landing.** Landing close to a target selected before launch has not yet been demonstrated. With parachute descent, it depends on a far more accurate navigation solution before parachute deployment, so that powered descent does not need prohibitively large divert manoeuvres.
- **Robustness to illumination.** Flight-heritage terrain relative navigation needs reference maps acquired under lighting close to that of the descent, which ties the landing time to the orbital imaging campaign. PHAROS aims to relax this constraint with a learning-based image processing layer that tolerates large differences in illumination and scale between onboard images and the map.

## Consortium

- [Nautilus](https://www.linkedin.com/company/spacenautilus/) (prime contractor): flight dynamics and navigation, the navigation filter, and a high-fidelity closed-loop 6DOF simulation environment for verification.
- [Machine Intelligence](https://www.linkedin.com/company/machine-intelligence-inc/): synthetic imaging based on its DLVS³ pipeline, for training and testing datasets.
- [SpaceR, SnT, University of Luxembourg](https://www.spacer.lu/): image processing for absolute and relative vision-based navigation.

## My contribution

I co-wrote the proposal and lead the University of Luxembourg work package, which provides the image processing core of the navigation system.

![Terrain relative navigation pipeline: a multimodal matcher registers the descent image to multi-resolution navigation and depth maps to estimate the lander pose](trn-pipeline.png)

- **Terrain relative navigation pipeline.** Building on [Geo-LoFTR](https://dpisanti.github.io/geo-loftr/), a learning-based multimodal matcher registers each descent image to georeferenced navigation maps at multiple resolutions. Attention-based modules fuse the map imagery with depth derived from a digital terrain model, adding geometric context where visual cues alone become ambiguous under adverse illumination.
- **Visual odometry.** Feature detection and image-to-image tracking provide high-rate relative motion estimates between absolute fixes. This limits drift compared with inertial-only navigation and adds redundancy against terrain relative navigation failures.
- **Onboard feasibility.** Lightweight feature extractors and matchers are traded off for compatibility with onboard computing constraints.
