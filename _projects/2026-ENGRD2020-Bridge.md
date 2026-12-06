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

| Parameter | Specified Value |
| :--- | :--- |
|  |  |

━━━━━━━━━━ 

**Bridge Diagram**

![Figure showing the design of the pedestrian bridge, the truss is shaped as a triangle with base length of 12m with a central vertical beam of length 3m and a centered diagonal beam between the end and the central beam connects to the top of the triangle]({{ '/assets/images/Bridge_diagram.png' | relative_url }})


━━━━━━━━━━ 

**Truss Data**

| Parameter | Value |
| :--- | :--- |
| Total weight (N)<br>Mass (kg)<br>M max (kNm)<br>Stress Max (Pa)<br>Shear Max (Pa)<br>FoS (Stress) Min<br>FoS (Shear) Min<br>FoS Min | 1704.858<br>173.787772<br>45<br><br><br><br><br> |

━━━━━━━━━━ 

**FBD of each Pin**

![Figure showing half of the pins of the truss as free body diagrams]({{ '/assets/images/Pin_FBDs.png' | relative_url }})


━━━━━━━━━━ 

**Analysis by Member**

| Member | Length (m) | Cross Sectional Area (m<sup>2</sup>) | Weight (N) | Load (kN) | Sense |
| AB | 6.708 | 0.060 | 309.919 | -1.160 | Compression |
| BD | 4.243 | 0.060 | 196.010 | 0.126 | Tension | 0.000 |  |  |  |  |
| BE | 3.000 | 0.060 | 138.600 | 0.190 | Tension | 0.000 |  |  |  |  |
| BF | 4.243 | 0.060 | 196.010 | 0.126 | Tension | 0.000 |  |  |  |  |
| BC | 6.708 | 0.060 | 309.919 | -1.160 | Compression | 0.000 |  |  |  |  |
| AD | 3.000 | 0.060 | 138.600 | 1.005 | Tension | 2.813 |  |  |  |  |
| DE | 3.000 | 0.060 | 138.600 | 0.916 | Tension | 2.813 |  |  |  |  |
| EF | 3.000 | 0.060 | 138.600 | 0.916 | Tension | 2.813 |  |  |  |  |
| FC | 3.000 | 0.060 | 138.600 | 1.005 | Tension | 2.813 |  |  |  |  |

━━━━━━━━━━ 

**Safety Analysis**

| Member | M<sub>max</sub> (kN) | Stress (kPa) | Factor of safety (Stress) | Shear Avg (kPa) | Factor of Safety (Shear) | 
| AB | 0.000 |  |  |  |  |
| BD | 0.000 |  |  |  |  |
| BE | 0.000 |  |  |  |  |
| BF | 0.000 |  |  |  |  |
| BC | 0.000 |  |  |  |  |
| AD | 2.813 |  |  |  |  |
| DE | 2.813 |  |  |  |  |
| EF | 2.813 |  |  |  |  |
| FC | 2.813 |  |  |  |  |

━━━━━━━━━━ 

**Sample Calculations**
