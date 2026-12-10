---
layout: project
title: Torque Wrench
description: For MAE-3270 Mechanics of Materials, 
technologies: [CAD, ANSYS]
image: TorqueWrench.jpeg
wide: true
---

## Baseline Design

### Results

1. First I used a MATLAB code to solve for the criteria of the base design, a deflection of 1in, safety factor of strength of 2, safety factor of crack growth of 2, and safety factor of fatigue of 1.5. The base design is a M42 Steel 16in x 0.45in x 0.5in rod and the MATLAB calculations produced the following result:
<br><br>
TorqueWrenchDesign<br>
Load point deflection = 0.4214 in (fails deflection criteria)<br>
Max normal stress = 35.56 ksi<br>
<br>
Safety factor for strength = 10.41<br>
Safety factor for crack growth = 1.063 (fails crack growth criteria)<br>
Safety factor for fatigue = 4.219<br>
<br>
Weight = 1.04 lb<br>
Material cost = $6.26<br>
Recyclable: yes<br>
Resistance to fresh water corrosion, acceptable<br>
Machinability rating, average<br>
<br>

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

### Questions

1. The hand calculation produced a max normal stress of 35.56 ksi, while the ANSYS result produces a max normal stress of  34.83 ksi, not significantly different, but enough the indicate a difference of methods. This is largely due to the mesh sizes not placing a node at every possible stress location, and only approximating the maximum by the largest stress on the neutral axis. Meanwhile, the hand calculations use an equation which assumes infinitesimally small elements, which give us a larger, more precise result.

2. The hand calculation produced a deflection of 0.4214in, while the ANSYS result produces a deflection of  0.4655in, not significantly different, but enough the indicate a difference of methods. This is again largely due to the meshing not producing an exact infinitesimal sheet of metal, but a series of beam theory calculations, which isn't able to fully encapsulate the behavior as much as an equation more closely approximating those tiny elements. A more accurate result by ANSYS could be produced as one's mesh element count approached infinity however.

## My Design

### Results

1. My result CAD Model is as follows, with dimensions 28in x 0.66in x 0.66in, found by iterating the MATLAB file for of before, with the newly selected material.
<br><img
  src="{{ '/assets/images/TorqueWrenchImprovedDesignCAD.png' | relative_url }}"
  alt="CAD Model of Improved Torque Wrench Design"
  style="max-width: 100%; height: auto;">

2. The material selected is Aluminum 6061 T6, for its ductility as to reach the deflection criteria without failure. In addition it is recyclable, resistiant to fresh water corrosion, and very machinabale, all making it a good choice for a mass produced, reliable tool.

3. Loads were applied to the Finite Element Model in ANSYS using the Static Structural Test, selecting force, and since the force is actually a moment L distance away from the end of the wrench, divided 600 lbf-in by the my wrench lever arm of 28 in, to get a magnitude of 21.43 lbf, and in the -Z axis direction. Selecting the end face of the wrench and inputting those parameters gives us the proper force conditions. For the boundary conditions I first selected the 4 side faces of the wrench head, as those would be the faces fixed in place by a nut when the wrench is in use. Then from the same static structural test menu, I selected displacement, and set all axis of displacement for those faces to zero, mimicking a fixed condition as this prevents any movements or rotations from these faces.
<br><img
  src="{{ '/assets/images/TorqueWrenchConditionsDiagram.png' | relative_url }}"
  alt="ANSYS stress result for the torque wrench"
  style="max-width: 100%; height: auto;">

4. Contour plot of maximum normall stress from Finite Element Analysis:
<br><img
  src="{{ '/assets/images/TorqueWrenchImprovedDesignStress.png' | relative_url }}"
  alt="ANSYS stress result for the torque wrench"
  style="max-width: 100%; height: auto;">

5. The maximum normal stress from the FEM calculation is around the head of the wrench, giving an absurdly high value of around 50,000ksi. However, due to stress concentrations, and while it might actually reach a value around this, it is not functionally it is being spread over such a small area around the head of the wrench, that it won't really experience any significant failures due to this stress, it would simply be tiny deformations around those edges. The real maximum normal stress occurs at a similar place to the base design, just slightly beyond the head, and along the neutral axis. The values match just about as well as with the base design too, with ANSYS finding 13.3 ksi, and hand calculations finding 12.5 ksi.

6. This design weights 1.19 lbs, would cost $1.54, is recyclable, resistant to fresh water corrosion, and easily machinable. All in all, making it a cheap and effective option satisfying all of our design goals.

### Reflection

1. There are a lot of other factors to consider in this design if it was to be manufactured and sold. They could include things like narrowing the shape down to something easier to hold, more cylindrical, while maintaining its strength in the points of higher stress concentration. Another factor would be the method with which you chose to machine it, as that can have an impact on the cost of the design, and would vary by material. Economically, a consideration could be location of where you manufacture or sell your wrench to maximize the profit or how you market it to customers.

2. To fully design this wrench it might take some specific analysis of the dimensions of a human hand and how it is able to best hold and output force into the wrench. This could impact the diameter of certain points, grips you could add, or even adjust the overall design and ratio of length to width/thickness. Skills to be able to manufacture such a wrench would include machining, probably with CNC, Lathe, Mill. In addition, while Aluminum 6061 T6 can often be purchased outright, if you were to start from scratch alloying, and heat treatment along with any metal working to shape it before reductive processes would be required.

3. This knowledge could be found through researching studies on hand size and grip to find the best position, or even just conducting your own surveys designing the shapes and diameters based upon measurements you take of people. The skills required would be more difficult, often these machining processes require someone already with the knowledge to teach you, but most machines come with instructions and industrial standards can provide a lot of knowledge and instruction as for how to be capable of manufacturing the wrench.

4. Lifelong learning is essential for engineers to continuously stay on top of the most up to date, safest, and most efficient methods for doing their jobs. On top of maximizing safety and their time, continuous learning ensures that you do not become stagnant in problem solving ability. Learning enables neural elasticity, which makes you more capable and more equiped to solve problems and think creatively, ensuring a better engineer.