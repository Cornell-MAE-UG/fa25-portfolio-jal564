---
layout: project
title: "Torque Wrench Design"
description: "Design and FEM analysis of a 600 in-lbf, 3/8 in drive horizontally indicating torque wrench (MAE 3270, Fall 2026)"
technologies: [ Granta, Fusion, Ansys]
image: /assets/images/CADface.png
---


# Torque Wrench Overview and Requirements

This project was assigned in order to help us realize the full design process, understanding how calculations about mechanical properties align with the design process. This process is super technically involved, which is why it used Fusion, Granta, and Ansys. We were tasked with designing a Torque Wrench that met several specified qualities.


The first step was building the hand calculations that would guide the rest of the processes. It was assumed that the torque wrench would act as a cantilever and from this assumption we could build all of our governing equations. Using the governing equastions we could find predictive dimensions. Using these predictions, we would then bring those results into Granta where a plethora of materials were siphoned through trying to find one that met all expectations. After this was done a model was built in Fusion and tested in ANSYS.


### Loading and boundary conditions

- Rated torque: T = 600 in-lbf, applied as a lateral force P = T/L
- Fatigue loading: fully reversed ±600 in-lbf for 10⁵ cycles (R = −1)
- Boundary condition: upper 0.4 in of the 3/8 in square drive is fixed

### Performance requirement

- Handle deflection at 600 in-lbf: at least 1.0 in

### Safety requirements

| Failure mode | Required safety factor |
| --- | --- |
| Static strength (yield or brittle fracture) | X<sub>o</sub> ≥ 2 |
| Crack growth from an assumed 0.04 in crack | X<sub>K</sub> ≥ 2 |
| Fatigue, 10⁵ cycles, fully reversed | X<sub>S</sub> ≥ 1.5 |

### Economic and environmental considerations

- Cost: choose a material with low cost and good machinability.
- Weight: not critical, but a lighter wrench is easier to handle.
- Sustainability: the material should be recyclable and resistant to fresh water corrosion.

### Equations used

- Load: P = T / L
- Max moment (at the drive): M = P·L = T = 600 in-lbf
- Rectangle: I = b h³ / 12, c = h/2
- Circle: I = π d⁴ / 64, c = d/2
- Max normal stress: σ<sub>max</sub> = M c / I (circle: σ<sub>max</sub> = 32M / (π d³))
- Deflection: δ = P L³ / (3 E I)
- Strength: X<sub>o</sub> = σ<sub>y</sub> / σ<sub>max</sub>
- Crack growth: K = 1.12 σ<sub>max</sub> √(πa), X<sub>K</sub> = K<sub>IC</sub> / K, a = 0.04 in
- Fatigue: X<sub>S</sub> = σ<sub>f</sub> / σ<sub>max</sub>
- Deflection vs. stress (circle): δ / σ<sub>max</sub> = 2L² / (3 E d)

# 1 The Baseline Design

## 1.1 Results

**1. Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.**

The baseline was modeled as clamped at the drive, with a lateral force acting on the face furthest away from the drive. The moment equaled 600/L which was calculated to be 37.5 lbf.

**Baseline inputs (M42 steel)**

| Input | Value |
| --- | --- |
| Rated torque, T | 600 in-lbf |
| Length, L | 16 in |
| Width, h | 0.45 in |
| Thickness, b | 0.50 in |
| Young's modulus, E | 32 × 10⁶ psi |
| Yield strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |

**Calculation**

- P = 600 / 16 = 37.5 lbf
- I = (0.50)(0.45)³ / 12 = 3.797 × 10⁻³ in⁴
- σ<sub>max</sub> = 600(0.225) / 3.797 × 10⁻³ = 35.56 ksi
- δ = 37.5(16)³ / [3(32 × 10⁶)(3.797 × 10⁻³)] = 0.421 in

**Results**

| Result | Value |
| --- | --- |
| Maximum normal stress | 35.56 ksi |
| Load point deflection | 0.421 in |
| Strength safety factor | 10.4 |
| Crack growth safety factor | 1.06 |
| Fatigue safety factor | 4.22 |

The maximum normal stress in the baseline is 35.56 ksi. The load point deflects 0.421 in. The strength safety factor is 10.4, the crack growth safety factor is 1.06 and the fatigue safety factor is 4.22.

These results are very similar to the ones calculated by hand. Unfortunately, this design fails the deflection requirements and fails the X<sub>K</sub> requirements. On the other hand the design was plenty strong and plenty durable, so it leaves room for modification.


**2. Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.**

<img src="{{ '/assets/images/BaselineBoundaryCond.png' | relative_url }}" alt="Baseline boundary condition" width="600">

*The upper 0.4 in of the drive is fixed in all directions.*

<img src="{{ '/assets/images/BaselineForce.png' | relative_url }}" alt="Baseline force" width="600">

*A force of 37.5 lbf is applied sideways at the end of the handle.*

<img src="{{ '/assets/images/BaselineDeformation.png' | relative_url }}" alt="Baseline deformation" width="600">

*The load point deflects 0.467 in.*
<!-- NOTE: FEM load point deflection = 0.467 in (Total Deformation max). -->

<img src="{{ '/assets/images/BaselineNormalStress.png' | relative_url }}" alt="Baseline normal stress" width="600">

*The maximum normal stress is 96.2 ksi, at the corner where the drive meets the handle.*
<!-- NOTE: Max normal stress (Z axis) = 96.2 ksi tension, -81.3 ksi compression, both at the corner where the drive meets the handle. -->

<img src="{{ '/assets/images/BaselinevonMises.png' | relative_url }}" alt="Baseline von Mises stress" width="600">

*The maximum von Mises stress is 165.5 ksi, at the corner where the drive meets the handle.*
<!-- NOTE: Max von Mises = 165.5 ksi at the drive/handle corner, below M42 yield (370 ksi). -->

In the FEM, the load point deflects 0.467 in, about 11% more than the hand calculation of 0.421 in. The maximum normal stress is 96.2 ksi in tension (81.3 ksi in compression), at the corner where the drive meets the handle. That is about 2.7 times the hand calculation of 35.56 ksi. The maximum von Mises stress is 165.5 ksi, which is below the 370 ksi yield strength.

## 1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

The FEM peaks around 96.2 while hand calculations result around 35.56 which is nearly 1/3 of that. This is because Beam Theory allows us to calculate for the beam but not the drive. Furthermore at a perfectly sharp corner stress is modeled to be infinite which is neither practical nor realistic. This is a result of the FEM's mathmateical modeling.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The results are within 11% of each other, being .467 and .421 respectively. The reason for this is that the hand calculations treat the centerline of the beam as a rigid wall. The FEM does not. In adition the FEM treats the transitory stage between the drive and the beam as able to rotate while beam theory does not.


# 2 My Design

## 2.1 Results

**1. Image(s) of CAD model. Must show all key dimensions.**

<img src="{{ '/assets/images/CADTopDown.png' | relative_url }}" alt="Top-down view of the wrench" width="600">

*Top-down view. The handle is a solid round bar 18 in long and 0.50 in in diameter, with the 3/8 in square drive at one end.*

<img src="{{ '/assets/images/CADface.png' | relative_url }}" alt="End view of the wrench" width="600">

*Drwaing of The Fusion Model.*

<img src="{{ '/assets/images/CADDrawing.png' | relative_url }}" alt="End view of the wrench" width="600">

*View from the handle end, showing the round 0.50 in cross-section and the drive.*


| Dimension | Value |
| --- | --- |
| Cross-section shape | Solid round |
| Diameter | 0.50 in |
| Length, drive to load point | 18 in |
| Overall length | 18 in |
| Drive size | 3/8 in square, 0.5 in long |

The handle is a solid round bar 0.50 in in diameter and 18 in long, with a 3/8 in square drive 0.5 in long.

I picked a round handle with a diameter only slightly larger than the drive head. This was fueled both by hand calculations and seeing it in the field. Adding the fillets felt natural knowing that there is more stress at rigid points. The rest of the dimensions were chosen in accordance to the hand calculations.

**2. Describe material used and its relevant mechanical properties.**

Material: Ti-6Al-2Sn-2Zr-2Mo, annealed (alpha-beta titanium alloy)

I chose this material because while sifting through the Granta database I noticed that titanium alloys were in the range of results that I was looking for. However as my search became more specific different iterations of titanium alloys failed in different ways. One of them would fail the X<sub>K</sub> requirement. Another was too expensive. This one met every criterion, leading it to be chosen.

The baseline material was too heavy, and deflected too little. Furthermore while needing more deflection we needed an increase in resilience towards fracturing. 

| Property | Granta range | Value used |
| --- | --- | --- |
| Young's modulus | 16.5–17.4 × 10⁶ psi | 17.4 × 10⁶ psi |
| Poisson's ratio | 0.31–0.337 | 0.32 |
| Yield strength | 135–176 ksi | 135 ksi |
| Fracture toughness | 58.2–64.6 ksi√in | 58.2 ksi√in |
| Fatigue strength (10⁵ cycles, R = −1) | 81.2–112 ksi | 81.2 ksi |
| Density | 0.161–0.164 lb/in³ | 0.164 lb/in³ |
| Price | $11.10–12.60/lb | $12.60/lb |
| Recyclable | Yes | |
| Fresh water durability | Corrosion resistant | |
| Machinability | Mildly difficult to machine | |

I used the conservative end of each range. I don't mess around haha. In all seriousness I wasn't concerned with if it was possible I just wanted a really good drive wrench.

**Hand calculation results**

- P = 600 / 18 = 33.3 lbf
- I = π(0.5)⁴ / 64 = 3.068 × 10⁻³ in⁴
- σ<sub>max</sub> = 32(600) / [π(0.5)³] = 48.9 ksi
- δ = 33.3(18)³ / [3(17.4 × 10⁶)(3.068 × 10⁻³)] = 1.21 in
- K = 1.12(48.9)√(π · 0.04) = 19.4 ksi√in

| Result | Value | Requirement |
| --- | --- | --- |
| Load point deflection | 1.21 in | ≥ 1.0 in |
| Maximum normal stress | 48.9 ksi | — |
| Strength safety factor | 2.76 | ≥ 2 |
| Crack growth safety factor | 3.00 | ≥ 2 |
| Fatigue safety factor | 1.66 | ≥ 1.5 |

The load point deflects 1.21 in. The maximum normal stress is 48.9 ksi. The strength safety factor is 2.76, the crack growth safety factor is 3.00 and the fatigue safety factor is 1.66.

The design meets every requirement. The fatigue was the controlling restraint as it was the closest and easiest to violate. My value was 1.66 and the requirement is 1.5.

**3. Diagram communicating how loads and boundary conditions were applied to your FEM model.**

<img src="{{ '/assets/images/TWBoundaryCond.png' | relative_url }}" alt="Boundary condition" width="600">

*The upper 0.4 in of the drive is fixed in all directions.*

<img src="{{ '/assets/images/TWForce.png' | relative_url }}" alt="Applied force" width="600">

*A force of 33.3 lbf is applied to the end of the handle, perpendicular to it in the horizontal plane.*

Material in ANSYS: E = 17.4 × 10⁶ psi, ν = 0.32. Force: 33.3 lbf at L = 18 in.

Exact same setup as the baseline. Zero displacement in the head. Force an the distant face.


**4. Contour plot of maximum normal stress from FEM**

<img src="{{ '/assets/images/TWNormalStress.png' | relative_url }}" alt="Normal stress" width="600">

*The maximum normal stress is 88.8 ksi in compression and 65.6 ksi in tension, at the corner where the drive meets the handle.*


**5. Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection**

<img src="{{ '/assets/images/TWDeformation.png' | relative_url }}" alt="Deformation" width="600">

*The load point deflects 1.27 in.*


<img src="{{ '/assets/images/TWvonMises.png' | relative_url }}" alt="Von Mises stress" width="600">

*The maximum von Mises stress is 111.1 ksi, at the corner where the drive meets the handle.*


| Result | FEM | Hand calculation |
| --- | --- | --- |
| Load point deflection | 1.27 in (about 5% higher) | 1.21 in |
| Maximum normal stress (anywhere) | 88.8 ksi compression, 65.6 ksi tension, at the drive–handle corner | 48.9 ksi |
| Maximum von Mises stress | 111.1 ksi, at the drive–handle corner (yield strength is 135 ksi) | — |

In the FEM, the load point deflects 1.27 in, about 5% more than the hand calculation of 1.21 in. The maximum normal stress is 88.8 ksi (compression), at the corner where the drive meets the handle. That is about 1.8 times the hand calculation of 48.9 ksi. The maximum von Mises stress is 111.1 ksi, which is below the 135 ksi yield strength.

The torque wrench sensitivity is 0.212 in per 100 in-lbf (1.27 in ÷ 600 in-lbf). The baseline's is 0.078 in per 100 in-lbf, so the new design is about 2.7 times more sensitive.

The FEM was only 5% higher than hand calculations, with the same reasons for the discrepancy as the baseline. However a reason it could be closer is the filleted nature of my design. Other discrepeancies such as the 1.8x difference in stress is because of a sharp corner.

**6. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.**

| Item | Value |
| --- | --- |
| Weight | 0.59 lb (baseline: 1.04 lb) |
| Material cost | $7.46 (0.59 lb × $12.60/lb; baseline: $6.26) |
| Recyclability | Recyclable |
| Machinability | Mildly difficult to machine |
| Corrosion resistance | Corrosion resistant |

The specimen weighs 0.59 pounds. The material cost is $7.46. The titanium is recyclable and corrosion resistant, but mildly difficult to machine.

This new design is around half the weight of the previous, but because the material being used is nearly twice as expensive the price is roughly equivalent. 7.46 dollars to 6.26 dollars. My design, justifying its one dollar increase in price is better resistant to corrosion, but also harder to machine.


## 2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

If I could find a way to make the tranistion from beam to head even less sharp I think it would improve the performance of the torque wrench. If I were to try and manufacture this produce I would further consider how the calibration changes over time, as well as address necesarry aesthetic changed as this current one looks robotic. I would through on a rubber grip as well.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

It would be necesarry to find machining costs, tool standards for certain jobs, and finding a way to meaningfully measure torque as what we have right now is just a thing that bends. 


**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

Despite Google not being allowed as an answer Google has plenty of resources that should definitly qualify such as online databases, ISO and ASTM being main examples. Furthermore handbooks from machininsts would be good information to take into account.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is really important from engineers. The layers that such a small project like a torque wrench have totally stack as the complexity rises. As you keep ebarking on larger and larger tasks it is important as an engineer to keep adding all your new skills into your "toolbox." Every new project will always have some relation to the ones you have done in the past, and any little insight can make a huge contribution to engineering success.