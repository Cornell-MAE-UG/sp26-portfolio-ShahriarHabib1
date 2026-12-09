---
layout: project
title: Pedestrian Gorge Bridge Truss Design
description: Designing a lightweight, safe pedestrian truss bridge across a 12 m gorge
image: /assets/images/truss.png
---

<h2>Find</h2>
<p>A lightweight, planar, pin-jointed truss bridge design that safely supports a pedestrian load across a narrow gorge while minimizing structural material and mass.</p>

<h2>Given</h2>
<p><b>Bridge span:</b> 12 m<br>
<b>Truss height:</b> 2.0–3.0 m (chosen: 3.0 m)<br>
<b>Bridge width:</b> 2.0 m<br>
<b>Maximum vertical load:</b> 30 kN (uniformly distributed across two symmetrical longitudinal trusses, 15 kN per truss)<br>
<b>Minimum factor of safety:</b> 2.0<br>
<b>Maximum allowable vertical deflection:</b> 25 mm<br>
<b>Support conditions:</b> Pin and roller</p>

<h2>Plan</h2>
<p>For this task, I decided to work backwards: start with the external loads, determine the internal force each member of the 3-bay Warren truss carries, and then use those loads to select a material and cross-section that satisfy the required factor of safety, deflection limit, and buckling resistance.</p>

<p>First, I distributed the 30 kN pedestrian load symmetrically across the two trusses (15 kN per truss) and found how much force acts on each bottom joint due to the distributed load.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/forceeachjoint.png">

<p>Next, I solved for the pin and roller support reactions and used the Method of Joints to find the internal tension and compression forces in every member of the truss.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/methodofjoints1.png">

<p>From the member force analysis, the maximum internal load is 6.67 kN (in top chords BD and DF in compression, and bottom chord CE in tension). Applying the required 2.0 factor of safety, the members must withstand at least 13.33 kN. I chose Aluminum 6061-T6 because I am familiar with its properties and its high strength-to-weight ratio, and I used its yield strength to calculate the minimum cross-sectional area needed to prevent yielding.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/highestforces.png">

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/aluminum.png">

<p>To check the 25 mm maximum vertical deflection requirement, I researched and applied the unit-load (virtual work) method. Maximum vertical deflection occurs along the midspan of the bottom longitudinal chord (member CE) under symmetric loading, so I placed a 1 kN downward virtual load at Joint C to solve for the virtual member forces.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/unitload1.png">

<p>I then compiled all member lengths, real forces, and virtual forces into a table to calculate the minimum cross-sectional area required to keep vertical deflection at or below 25 mm. I found that A<sub>min</sub> must be at least 65.33 mm<sup>2</sup> to satisfy the deflection limit—making deflection more restrictive than pure yield stress.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/unitload2.png">

<p>Because the top chords and end diagonals are in compression over 3.6 m to 4.0 m spans, I also calculated the minimum area moment of inertia (I) required to prevent Euler buckling with a 2.0 factor of safety.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/inertia.png">

<p>To achieve high buckling resistance without excessive weight, I selected a hollow square tube cross-section and tested different outer widths with a 5 mm wall thickness until the geometry satisfied the minimum required moment of inertia.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/widths.png">

<h2>Final Design &amp; Verification</h2>
<p>An outer width of 60 mm with a wall thickness of 5 mm (cross-sectional area of 1,100 mm<sup>2</sup> per member) satisfies the yield stress, 25 mm vertical deflection, and Euler buckling requirements. Using the density of Aluminum 6061-T6 (2,710 kg/m<sup>3</sup>) across both longitudinal trusses, the total structural mass of the truss system comes out to 124.117 kg. When this self-weight is added back into the loading analysis, the bridge remains well within the 2.0 factor of safety and 25 mm deflection limit.</p>

<p><i>AI Disclosure: Google Search AI and Gemini were used to learn the unit-load (virtual work) method for truss deflection, verify Euler buckling equations, and format the final portfolio write-up. All internal force calculations, spreadsheet tables, and cross-section sizing iterations were independently computed and verified.</i></p>
