## Overview

In this section, we will look into the 3D modeling process used for designing various components of the drone. We'll cover the software used and the evolution of our designs and ideas.

![a0a4329a130663cdb6a98496fe63a3ec](https://github.com/JSA02/r2d3-drone/assets/40263997/abd8f53a-6c71-41cd-9aee-06b2f1cae028)

## Index

## Original Idea

Our initial design idea was quite unique: a drone encased in a sphere. This design had two main goals:

1. **Protection in Various Spaces:** The sphere would allow the drone to safely navigate through both tight and open areas, reducing the risk of accidents, like running into furniture.


2. **Safety:** The spherical shape is also crucial for protecting the drone's surroundings. It prevents outside obstacles from coming into contact with the high-speed spinning propellers.

### Staying True to Our Original Design

Throughout the development process, we kept close to this original concept. To give you a better idea of what we envisioned, here's a link to the 3D model of our drone chassis:

![All](https://github.com/JSA02/r2d3-drone/assets/40263997/0306285b-01b5-4ff6-afe4-ee4d14b88a19)

This model illustrates the basic design and structure we started with and refined over time.

## Phase one

During this particular phase of the project the goal was to create a functional drone using readily available materials. This approach was less about designing from scratch and more about adapting and optimizing what we already had.

### Measuring and Sizing

While we didn't rely heavily on modeling during this phase, the existing drone played a crucial role. We used it to take measurements, ensuring that our design would be as compact as possible while still accommodating all the essential components. These components are detailed in the [Electronics section](https://github.com/JSA02/r2d3-drone/wiki/Electronics).

This practical, measure-and-fit approach helped us refine the size of our drone, striking a balance between minimal dimensions and functional necessity.

## Phase two

After mastering the electronics in phase one, we moved towards our main goal: creating a compact drone suitable for navigating close spaces. This phase involved designing the drone to fit within our envisioned spherical enclosure.

### Choice of Software

#### FreeCAD
For the majority of our component design, we chose **FreeCAD**. Its diverse range of tools, especially the 'building from sketches' feature, was invaluable. Another significant reason for selecting FreeCAD was its open-source nature. This allows us to not only share our designs but also enables others to freely access and improve upon them using the same platform.

#### OpenSCAD for Propellers
In addition to FreeCAD, we employed **OpenSCAD** for the propeller designs. Although FreeCAD includes OpenSCAD functionality, we opted to use OpenSCAD as a standalone application.

Through these software choices, we were able to progress towards a drone design that was both compact and customizable.

## First version

We started this version by designing a croquis with the measures we had taken in phase one. This way we ended up having a nice base to work from:

<p align="left">
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/initial_croquis.png" alt="initial croquis" width="200" height="200"/>
</p>

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/complete_croquiis.png" alt="complete croquis" width="200" height="200"/>
</p>
<p align="right">
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/extruded.png" alt="extruded" width="200" height="200"/>
</p>

