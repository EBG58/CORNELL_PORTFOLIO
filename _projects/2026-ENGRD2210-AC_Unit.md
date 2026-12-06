---
layout: project
title: AC Unit Redesign
description: Analyzing an AC Unit using R-134a then switching it to R-1234yf
technologies: 
  - pen
  - paper
  - and calculator
featured: true   
image: /assets/images/AUTOZONE_SCREENSHOT.png
imagealt: AC unit diagram from Autozone article "How Your Car’s AC Works".
---

━━━━━━━━━━ 

**Fixed Design Requirements**

| Parameter | Specified Value |
| :--- | :--- |
|Evaporator cooling capacity, Q̇<sub>e</sub><br>Evaporator saturation temperature, T<sub>e</sub><br>Condenser saturation temperature, T<sub>c</sub><br>Compressor inlet superheat<br>Condenser outlet subcooling<br>Compressor isentropic efficiency, η<sub>c</sub><br>Expansion valve |6.50 kW<br>5°C<br>50°C<br>0K<br>0K<br>0.75<br>Isenthalpic |

━━━━━━━━━━ 

**Cycle Diagram**

![Figure showing the design of the AC unit and the stages of the cycle, state 1 enters compressor then moves through condenser to expansion valve and finally returns to compressor to finish the cycle.]({{ '/assets/images/AC-UNIT-Figure.png' | relative_url }})

━━━━━━━━━━ 

**State Table**

| State | R-134a | R-1234yf |
| :---: | :--- | :--- |
| 1<br>(Saturated Vapor) | p<sub>1</sub> = 3.626 bar<br>T<sub>1</sub> = 5°C<br>h<sub>1</sub> = 250.665 kJ/kg<br>s<sub>1</sub> = 0.91595 kJ/kgK<br>v<sub>1</sub> = 0.05625 m<sup>3</sup>/kg<br>V̇<sub>1</sub> = 0.002830 m<sup>3</sup>/s | p<sub>1</sub> = 3.73 bar<br>T<sub>1</sub> = 5°C<br>h<sub>1</sub> = 366.52 kJ/kg<br>s<sub>1</sub> = 1.5987 kJ/kgK<br>v<sub>1</sub> = 0.0481 m<sup>3</sup>/kg<br>V̇<sub>1</sub> = 0.0032342 m<sup>3</sup>/s|
| 2s<br>(Isentropic Saturated Mixture) | p<sub>2s</sub> = p<sub>1</sub> = 13.189 bar<br>h<sub>2s</sub> = 277.33 kJ/kg<br>s<sub>2s</sub> = s<sub>1</sub> = 0.91595 kJ/kgK | p<sub>2s</sub> = p<sub>1</sub> = 3.73 bar<br>h<sub>2s</sub> = 388.5875 kJ/kg<br>s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/kgK<br>x<sub>2s</sub> = 0.9722 |
| 2<br>(Actual Saturated Liquid) | p<sub>2</sub> = 13.189 bar<br>h<sub>2</sub> = 286.22 kJ/kg | p<sub>2</sub> = 13.02 bar<br>h<sub>2</sub> = 269.85 kJ/kg|
| 3<br>(Saturated Liquid) | p<sub>3</sub> = 13.189 bar<br>T<sub>3</sub> = 50°C<br>h<sub>3</sub> = 121.465 kJ/kg | p<sub>3</sub> = 13.02 bar<br>T<sub>3</sub> = 50°C<br>h<sub>3</sub> = 269.85 kJ/kg |
| 4<br>(Saturated Vapor) | p<sub>4</sub> = 3.626 bar<br>h<sub>4</sub> = h<sub>3</sub> = 121.465 kJ/kg<br>x<sub>4</sub> = 0.329 | p<sub>4</sub> = 3.73 bar<br>h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg<br>x<sub>4</sub> = 0.0.39585 |

━━━━━━━━━━

**Sample Calculations**

x<sup>2s</sub> = s<sub>2s</sub> - s<sub>f</sub> / s<sub>g</sub> - s<sub>f</sub> 

h<sup>2s</sub> = h<sup>f</sub> + x<sup>2s</sub> (h<sup>g</sub> - h<sup>f</sub> ) 

η<sub>c</sub> = h<sub>2s</sub> - h<sub>1</sub> / h<sub>2</sub> - h<sub>1</sub>

q<sub>e</sub> = h<sub>1</sub> - h<sub>4</sub> 

ṁ = Q̇<sub>e</sub> / q<sub>e</sub>

Ẇ <sub>c</sub> = ṁ (h<sup>2</sub> - h<sup>1</sub>)

COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ <sub>c</sub>

Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ <sub>c</sub>

V̇ = ṁ (v<sub>1</sub>)

% change = ((new - old) / old) * 100

━━━━━━━━━━ 

**Comparing Refridgerants**

| Results | R-134a | R-1234yf | Percent Change |
| :---: | :--- | :--- | :--- |
| ṁ | 0.05031 kg/s | 0.06724 kg/s | 33.65% |
| V̇<sub>c</sub> | 0.002830 m<sup>3</sup>/s | 0.0032342 m<sup>3</sup>/s | 14.5% |
| Compressor Power | 1.79 kW | 1.9784 kW | 10.5% |
| Cooling COP | 3.63 | 3.2855 | 9.49% |
| condenser heat-rejection | 8.29 kW | 8.4784 kW | 2.27% |

━━━━━━━━━━ 

**Reflection**

The new refrigerant is more efficient as seen by the fact that when comparing the results of just changing the refrigerant used and not changing the actual AC unit, it is clear that in every case the percent change is positive. This means that under the same conditions the new refrigerant R-1234yf, is able to exceed the old refrigerants work. Thus to keep the original stats of the AC unit, one would need to reduce the amount of new refrigerant used. 
