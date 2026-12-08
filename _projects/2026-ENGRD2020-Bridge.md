---
layout: project
title: Pedestrian Bridge Design
description: Proposing, Designing, and Analyzing a truss style bridge under real world circumstances
technologies: 
  - pen
  - paper
  - calculator
  - and excel
featured: true   # change to true to always show this project on your home page
image: /assets/images/Bridge Image.png
imagealt: Drawing of my pedestrian bridge design
---

━━━━━━━━━━ 

**Fixed Design Requirements**

| Parameter | Specified Value | Units |
| :--- | :--- | :--- |
| Bridge Span | 12 | m |
| Truss Height Maximum | 3 | m |
| Truss Height Minimum |  2| m |
| Bridge Width | 2 | m |
| Maximum Vertical Load | 30 | kN |
| Minimum Factor of Safety | 2 | n/a |
| Maximum Allowable Vertical Deflection | 25 | mm |
| Support Conditions | pin and roller | n/a |
| Structural Configuration | planar, pin-jointed truss | n/a |

━━━━━━━━━━ 

**Assumptions**

 * All members are straight and homogenous
 * All joints are pins
 * All applied loads occur at joints
 * Trusses are rigid

━━━━━━━━━━ 

**Bridge Diagram**

![Figure showing the design of the pedestrian bridge, the truss is shaped as a triangle with base length of 12m with a central vertical beam of length 3m and a centered diagonal beam between the end and the central beam connects to the top of the triangle]({{ '/assets/images/Bridge_diagram.png' | relative_url }})

━━━━━━━━━━ 

**Truss Data**

| Parameter | Value |
| :--- | :--- |
| Total weight (N) | 7427.9 |
|Mass (kg) | 757.2 | 

━━━━━━━━━━

**Material Data**

| Western White Pine |  |
| :--- | :--- |
| Specific Weight (kg/m<sup>3</sup>) | 390 |
| Tensile Yield Strength (MPa) | 34.8 |
| Shear Yield Strength (MPa) | 7.2 |
| Modulus of Elasticity (GPa) | 10.07 |
| Modulus of Rigidity (GPa) | 64 |
| Length (cm) | 10.16 |
| Width (cm) | 5.08 |
| Area (m<sup>2</sup>) | 0.516 |

━━━━━━━━━━ 

**FBD of each Pin**

![Figure showing half of the pins of the truss as free body diagrams]({{ '/assets/images/Pin_FBDs.png' | relative_url }})

━━━━━━━━━━ 

**Sample Calculations**

Pin A:

∑F<sub>y</sub> = 0 = -30/8 + 15 + W<sub>truss</sub>/2 + AB<sub>y</sub> - (1/2)W<sub>AB</sub> - (1/2)W<sub>BF</sub>

∑F<sub>x</sub> = 0 = AD + AB<sub>x</sub>

Pin B:

∑F<sub>y</sub> = 0 = -AB<sub>y</sub> - BD<sub>y</sub> - BE - BF - BC - (1/2)W<sub>AB</sub> - (1/2)W<sub>BD</sub> - (1/2)W<sub>BE</sub> - (1/2)W<sub>BC</sub> - (1/2)W<sub>BF</sub>

∑F<sub>x</sub> = 0 = -AB<sub>x</sub> - BD<sub>x</sub> + BF<sub>x</sub> + BC<sub>x</sub>

Pin D:

∑F<sub>y</sub> = 0 = -30/4 + BD<sub>y</sub> - (1/2)W<sub>AD</sub> - (1/2)W<sub>BD</sub> - (1/2)W<sub>DE</sub> 
∑F<sub>x</sub> = 0 = -AD + DE + BD<sub>x</sub>

Pin E:

∑F<sub>y</sub> = 0 = -30/4 + BE - (1/2)W<sub>DE</sub> - (1/2)W<sub>BE</sub> - (1/2)W<sub>DE</sub> - (1/2)W<sub>EF</sub>

∑F<sub>x</sub> = 0 = -DE + EF

━━━━━━━━━━ 

**Analysis by Member**

| Member | Length (m) | Cross Sectional <br>Area (m<sup>2</sup>) | Weight (N) | Load (kN) | Sense |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AB | 6.708 | 0.516 | 1350.294 | -4.987 | Compression | 
| BD | 4.243 | 0.516 | 854.001 | 0.615 | Tension | 
| BE | 3.000 | 0.516 | 603.870 | 1.035 | Tension | 
| BF | 4.243 | 0.516 | 854.001 | 0.615 | Tension | 
| BC | 6.708 | 0.516 | 1350.294 | -4.987 | Compression | 
| AD | 3.000 | 0.516 | 603.870 | 4.319 | Tension | 
| DE | 3.000 | 0.516 | 603.870 | 3.884 | Tension | 
| EF | 3.000 | 0.516 | 603.870 | 3.884 | Tension | 
| FC | 3.000 | 0.516 | 603.870 | 4.319 | Tension | 

━━━━━━━━━━ 

**Safety Analysis by Member**

| Member | Stress (kPa) | Factor of safety (Stress) x10<sup>-6</sup> |
 :--- | :--- | :--- |
| AB | -9.662 | 3.602 | 
| BD | 1.192 | 29.189 | 
| BE | 2.004 | 17.361 | 
| BF | 1.192 | 29.189 | 
| BC | -9.662 | 3.602 | 
| AD | 8.368 | 4.159 | 
| DE | 7.525 | 4.625 | 
| EF | 7.525 | 4.625 | 
| FC | 8.368 | 4.159 | 

**Safety Analysis of Full Truss**

| :--- | :--- |
| M<sub>max</sub> (kNm) | 45.0 |
| Stress Max (kPa) | 9.7 |
| Shear Max (kN) | 15.0 |
| Factor of Safety (Stress) Min | 3601.7 |
| Factor of Safety (Shear) Min | 480.0 |
| Factor of Safety Min | 480.0 |

━━━━━━━━━━ 

**Reflection**

The truss I designed is unnecessarily sturdy for the required circumstances. The smallest size of wood that can be purchased to build this bridge is a 2x4, so I chose that size to reduce as much weight as possible from my truss. Since this truss is symmetrical along pin B and symmetrical from one side to the other, I only needed to analyze a quarter of the whole truss. Since pins do not resist rotation, my assumption of pin joints means that I could not analyze individual moments in each member, so I analyzed shear and bending in the bottom beam of the bridge treating it as a single 12 meter long beam.





