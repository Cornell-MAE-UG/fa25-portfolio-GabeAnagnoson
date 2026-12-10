---
layout: project
title: Torque Wrench
description: For MAE-3270 Mechanics of Materials, 
technologies: [CAD, Ansys]
image: TorqueWrench.jpeg
wide: true
---

## Baseline Design

# Results

1. First I used a MATLAB code to solve for the criteria of the base design, a deflection of 1in, safety factor of strength of 2, safety factor of crack growth of 2, and safety factor of fatigue of 1.5. The base design is a M42 Steel 16in x 0.45in x 0.5in rod and the MATLAB calculations produced the following result:

TorqueWrenchDesign
Load point deflection = 0.4214 in (fails deflection criteria)
Max normal stress = 35.56 ksi

Safety factor for strength = 10.41
Safety factor for crack growth = 1.063 (fails crack growth criteria)
Safety factor for fatigue = 4.219

Weight = 1.04 lb
Material cost = $6.26
Recyclable: yes
Resistance to fresh water corrosion, acceptable
Machinability rating, average

2. Next, we used ANSYS to complete a Finite Element Model of this base design for the torque wrench to compare to our hand calculations. 
<p>The ANSYS result for deflection is:</p>
<img
  src="{{ '/assets/images/TorqueWrenchBaseDesignAnsysDeflection.png' | relative_url }}"
  alt="ANSYS deflection result for the torque wrench"
  style="max-width: 100%; height: auto;">

<p>The ANSYS result for stress is:</p>
<img
  src="{{ '/assets/images/TorqueWrenchBaseDesignAnsysStress.png' | relative_url }}"
  alt="ANSYS stress result for the torque wrench"
  style="max-width: 100%; height: auto;">

# Questions

1. The hand calculation produced a max normal stress of 35.56 ksi, while the ANSYS result produces a max normal stress of  34.83 ksi, not significantly different, but enough the indicate a difference of methods. This is largely due to the mesh sizes not placing a node at every possible stress location, and only approximating the maximum by the largest stress on the neutral axis. Meanwhile, the hand calculations use an equation which assumes infinitesimally small elements, which give us a larger, more precise result.

2. The hand calculation produced a deflection of 0.4214in, while the ANSYS result produces a deflection of  0.4655in, not significantly different, but enough the indicate a difference of methods. This is again largely due to the meshing not producing an exact infinitesimal sheet of metal, but a series of beam theory calculations, which isn't able to fully encapsulate the behavior as much as an equation more closely approximating those tiny elements. A more accurate result by ANSYS could be produced as one's mesh element count approached infinity however.

## My Design

# Results

1. <p>My result for stress is:</p>
<img
  src="{{ '/assets/images/TorqueWrenchBaseDesignAnsysStress.png' | relative_url }}"
  alt="ANSYS stress result for the torque wrench"
  style="max-width: 100%; height: auto;">
