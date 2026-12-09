---
layout: project
title: Bridge Design
description: Statics Portfolio Project
technologies:
  - Structural Design
  - Engineering Documentation

featured: True   # change to true to always show this project on your home page
image: /assets/images/Adobe Express - IMG_2775 newer.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

> 📄 **Note** All calculations were done on paper, and are pictured at the bottom of this page.

As part of my Statics and Mechanics of Solids course, I was tasked to build a bridge using the following design specifications:

|Parameter| Design specification|
|Bridge span |12 m|
|Truss height |2.0–3.0 m|
|Bridge width| 2.0 m|
|Maximum vertical load| 30 kN|
|Minimum factor of safety |2.0|
|Maximum allowable vertical deflection |25 mm |
|Support conditions |Pin and roller|
|Structural configuration |Planar, pin-jointed truss|

The specified loading conditions are as followed:
- The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
- The loading must be transferred symmetrically to the two longitudinal trusses.
- Include the self-weight of the truss members in your final design verification

Additional Design Requirements:
• Rigid • Constructed from straight members connected by idealized pin joints • Symmetrical about the centerline of the bridge.

To start my design process, I wanted to see these loading conditions in the absolute most basic case bridge. During this stage, I also looked at material properties and ruled out copper and cast iron, as they are heavier and have lower elastic moduli. I considered only rolled steel shapes in my design process, as they have easily accesible geometric and materials information.

Next, I decided to use to bridge shapes I see most often to asses the structural and load bearing differences between them. I sketched some variations of designs attempting to have the minimum zero force members. My sign convention considers tension as positive, and compression as negative.

![truss 1]({{ "/assets/images/Adobe Express - D1.jpg" | relative_url }})

|Member(s) | Force|
|AD, EC | -7.5KN*sqrt(h^2+9)/h|
|AB, BC | 22.5KN*m/h|
|DB, EB | 7.5KN*sqrt(h^2+9)/h|
|DE | 0 |

![truss 2]({{ "/assets/images/Adobe Express - D2.jpg" | relative_url }})

|Member(s) | Force|
|AB, BC | 45KN*m/h|
|AD, CD | -7.5KN*sqrt(h^2+36)/h|
|DB | 15KN|

![truss 4]({{ "/assets/images/Adobe Express - D4.jpg" | relative_url }})

|Member(s)| Force|
|AB, CB|7.5KN/h|
|AD, EC|-7.5KN*sqrt(h^2+1)/h|
|DB, EB|-7.5KN*sqrt(h^2+5)/h|
|DE|45KN/h|

![truss 3]({{ "/assets/images/Adobe Express - D3.jpg" | relative_url }})

|Member(s) | Force|
|AB, DE|22.5KN*m/h|
|BC, DC|30KN/h|
|FG, HG|-22.5KN/h|
|AF, HE|-7.5KN*sqrt(h^2+9)/h|
|BG, DG|-7.5KN*sqrt(h^2+9)/h|
|BF, HD|7.5KN|
|GC|15KN|

This bridge has the lowest overall force values in its members, so I picked this design. I picked the height to be 3m since this will result in the lowest load on each member. Now, I assesed the deflection in terms of A so that I could pick the I-beam dimensions that fit our constraints.

Based on my results, the allowable cross sectional area of the bridge is 115.69mm^2 meaning there are very little constraints on area. I am a bit skeptical about this result, because it is so small, and could possibly indicate error in my assumptions. It could also mean that the bridge would benefit from the use of a lighter material with a larger cross section to minimize area and cost.

My final bridge design:

|Wide Flange Designation|W100x19.3|
|Height|3m|
|Weight|1707.3kg|

![truss 2]({{ "/assets/images/Adobe Express - IMG_2775 new.jpg" | relative_url }})

Calculations:

|![truss 2]({{ "/assets/images/Adobe Express - IMG_2769.jpg" | relative_url }})| ![truss 2]({{ "/assets/images/Adobe Express - IMG_2770.jpg" | relative_url }})| 

|![truss 2]({{ "/assets/images/Adobe Express - IMG_2771.jpg" | relative_url }})|![truss 2]({{ "/assets/images/Adobe Express - IMG_2772.jpg" | relative_url }})|

|![truss 2]({{ "/assets/images/Adobe Express - IMG_2773.jpg" | relative_url }})|![truss 2]({{ "/assets/images/Adobe Express - IMG_2774.jpg" | relative_url }})| 

|![truss 2]({{ "/assets/images/Adobe Express - IMG_2775.jpg" | relative_url }})|