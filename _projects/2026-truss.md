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
<b>Truss height:</b> 3.0 m<br>
<b>Bridge width:</b> 2.0 m<br>
<b>Maximum vertical load:</b> 30 kN (uniformly distributed across two symmetrical longitudinal trusses, so 15 kN per truss)<br>
<b>Minimum factor of safety:</b> 2.0<br>
<b>Maximum allowable vertical deflection:</b> 25 mm<br>
<b>Support conditions:</b> Pin and roller</p>

<h2>Plan</h2>
<p>For this task, I decided on this plan: design a truss, start with the external loads, determine the internal force each member of the truss will have, and then use those loads to select a material and cross-section that satisfy the required factor of safety, deflection limit, and buckling resistance. I designed a basic/random truss with the intention of changing it later if necessary, and after comparing it to other trusses I found online, I learned that it has a name: the Warren truss.</p>

<p>First, I distributed the 30 kN pedestrian load symmetrically across the two trusses (15 kN per truss) and modeled one side of the truss, to find how much force acts on each bottom joint due to the distributed load.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/forceeachjoint.png" style="max-width: 600px; width: 100%; height: auto;">

<p>Next, I solved for the pin and roller support reactions and used Method of Joints to find the internal tension and compression forces in every member of the truss.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/methodofjoints1.png" style="max-width: 600px; width: 100%; height: auto;">
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/internalforces.png" style="max-width: 600px; width: 100%; height: auto;">

<p>From the member force analysis, the maximum internal load is 6.67 kN . Applying the required 2.0 factor of safety, the members must withstand at least 13.33 kN. I had to pick a material now, and I just chose Aluminum 6061-T6 because I've worked with it before. I used its yield strength to calculate the minimum cross-sectional area needed to prevent yielding.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/highestforces.png" style="max-width: 600px; width: 100%; height: auto;">

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/aluminum.png" style="max-width: 600px; width: 100%; height: auto;">

<p>I used Google AI to teach me unit load method and learned that max vertical deflection happens along the midspan of the bottom longtitudinal member (assuming symmetric loads), meaning member CE. I placed a 1 kN downward virtual load at Joint C to solve for the virtual member forces.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/unitload1.png" style="max-width: 600px; width: 100%; height: auto;">

<p>I then compiled all member lengths, real forces, and virtual forces into a table to calculate the minimum cross-sectional area required to keep vertical deflection at or below 25 mm. I found that A<sub>min</sub> actually has to be at least 65.33 mm<sup>2</sup></p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/unitload2.png" style="max-width: 600px; width: 100%; height: auto;">

<p>Now I had to consider buckling, meaning I had to calculate the minimum area moment of inertia, I, with a 2.0 factor of safety.</p>

<img src="/sp26-portfolio-ShahriarHabib1/assets/images/inertia.png" style="max-width: 600px; width: 100%; height: auto;">

<p>I decided to choose a hollow square tube b/c I know they have higher moment of inertia's for the same cross-sectional area/amount of material, and I tried a 6 mm wall thickness. With that, the minimum outer wall width needed was 48.3 mm, so I rounded up to 50 mm outer and 38 mm inner, and that satisfied the minimum I.</p>

<p>I also had to make sure that it still satisfied the previous A<sub>min</sub>, which it does. I went and also found the weight of each bar using that area.</p>
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/newhollowarea.png" style="max-width: 600px; width: 100%; height: auto;">

<p>Now, we have to make sure that the truss can still support the original load plus the weight of the members. Each bar is supported by two joints, halving the extra weight each joint experiences. I found the new total load on each joint, and then used that to find the new internal member forces.</p>
jointloads.png
aluminumforce.png
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/jointloads.png" style="max-width: 600px; width: 100%; height: auto;">
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/aluminumforce.png" style="max-width: 600px; width: 100%; height: auto;">


<p>And then I checked that factor of safeties are met with these new max forces, for yielding and buckling, and that it the requisite area to not deflect more than 25 millimeters. It does satisfy all 3 of those conditions.</p>
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/checkaluminum.png" style="max-width: 600px; width: 100%; height: auto;">

<h2>Final Design</h2>
<p>Warren truss, 12 meters long, 3 meters tall,  made of aluminum 6061-t6, square hollow tube with 50 mm outer diameter and 6 mm wall thickness.</p>
<img src="/sp26-portfolio-ShahriarHabib1/assets/images/finaltruss.png" style="max-width: 600px; width: 100%; height: auto;">
