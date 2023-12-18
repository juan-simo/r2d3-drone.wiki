## Overview

In this section, we will look into the 3D modeling process used for designing various components of the drone. We'll cover the software used and the evolution of our designs and ideas.

![a0a4329a130663cdb6a98496fe63a3ec](https://github.com/JSA02/r2d3-drone/assets/40263997/abd8f53a-6c71-41cd-9aee-06b2f1cae028)

## Index
* [Overview](#overview)
* [Original Idea](#original-idea)
* [Phase One](#phase-one)
* [Phase Two](#phase-two)
    * [Choice of Software](#choice-of-software)
    * [First Version](#first-version)
    * [Second Version](#second-version)
    * [Working Version](#working-version)
    * [Propellers](#propellers)
* [Phase Three](#phase-three)
    * [Chassis](#chassis)
    * [Gimbal](#gimbal)
    * [Sphere](#sphere)

## Original Idea

Our initial design idea was quite unique: a drone encased in a sphere. This design had two main goals:

1. **Protection in Various Spaces:** The sphere would allow the drone to safely navigate through both tight and open areas, reducing the risk of accidents, like running into furniture.


2. **Safety:** The spherical shape is also crucial for protecting the drone's surroundings. It prevents outside obstacles from coming into contact with the high-speed spinning propellers.

Throughout the development process, we kept close to this original concept. To give you a better idea of what we envisioned, here's a link to the 3D model of our drone chassis:
<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/0306285b-01b5-4ff6-afe4-ee4d14b88a19" alt="r2d3-drone logo"/>
</p>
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

### First Version

The development of our first version began with designing a sketch (croquis) based on the measurements taken in phase one. This provided us with a solid foundation to build upon. Below are the images showcasing the stages of our design process:

<div align="center">
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/initial_croquis.png" alt="Initial Croquis" width="200" height="200"/>
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/complete_croquiis.png" alt="Complete Croquis" width="200" height="200"/>
  <img src="https://github.com/JSA02/r2d3-drone/blob/main/doc/img/chassis/extruded.png" alt="Extruded" width="200" height="200"/>
</div>

1. **Initial Sketch:** The first image represents the initial croquis, giving us a basic outline to start with.

2. **Complete Sketch:** The second image shows the complete croquis with detailed dimensions and layout.

3. **3D Model:** The third image is of the extruded 3D model, bringing our first design to life from the sketches.

These images illustrate the step-by-step progression from a sketch to a 3D model.

Building upon the initial layer and additional sketches, we achieved our first tangible milestone: the first 3D-printed version of our drone. This design incorporated a top base for the flight controller and a lower cage for the battery. Strategically placing the battery below was crucial for stability, especially when the drone operated inside the sphere, where there is no ground contact at the starting point.

#### First Printed Model

Here is how our first printed version looked:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/93c982fe-38f8-4d15-a325-deaccfdf73ff" alt="r2d3-drone version 1"/>
</p>

### Second version

However, we soon realized the need for modifications to accommodate cables for the motors and to connect the controller to the computer. After evaluating several designs, we settled on this as our next version to be 3D printed:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/354be9cc-838c-4792-8c81-9208a72aee9a" alt="r2d3-drone version 3"/>
</p>

We noticed a need for larger propellers for better flight, which led to a slight increase in the drone's size as you can apreciate. Here's a comparison showing the propeller size change:


<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/b91d28b3-389d-4341-9ffa-8b7c97a91510" alt="r2d3-drone propeller comparison" width="500" height="500"/>
</p>

While we initially designed some holes in order to fit a lid for cable management and securing components. Tape proved more effective for these purposes, so the final version has a simplified, rectangular lid which is in our repository for those interested.


### Working version

During the assembly process, we encountered a challenge with the motor mounts. The screws we had and the base shape of the motors didn't provide the strong, secure attachment we needed. To fix this, we took precise measurements of the motors and screws, which we couldn't do earlier as they were part of the phase one drone. Using these measurements, we modified our model to include custom holes that perfectly fit the motor mounts:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/90df31de-96f2-44d6-9d69-a360470cb4b5" alt="R2D3-Drone Version 5"/>
</p>


With these modifications, we successfully created a fully functional drone. Every part of the chassis was designed and printed by our team. 

### Propellers
In our propeller design, we created four different versions. While each varies in size and attack angle, they are visually similar, so we've chosen not to include images of all four. However, these subtle differences are critical for optimizing drone performance under different conditions.

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/61f602dd-cec8-456a-b5a1-abc0567984b2" alt="R2D3-Drone Propeller"/>
</p>

A key aspect of our design was the choice of toroidal propellers. This decision was driven by the need to minimize noise — a challenge exacerbated by the imperfections inherent in the 3D printing process. Toroidal propellers are better suited for reducing noise levels, making them an ideal choice for our drone.

#### Accessing Our Designs
You can find all the FreeCAD files of our drone in our repository. The files for this working version are available in the [Working Versions](https://github.com/JSA02/r2d3-drone/tree/main/hw/tests) section, and other test designs can be found under [Tests](https://github.com/JSA02/r2d3-drone/tree/main/hw/tests).

This version marks a significant milestone in our project, showcasing our ability to design and fabricate a drone that meets our specific requirements and goals.

About the propelleres, we wont include images of all the four existing versions due to their similarity. However  you may find that we designed four different versions adjusting size and atack angle. Its important to notice we designed toroidal propellers because with the imperfections carried in the printing proces we needed something that made as litle as possible noise.


## Phase three

### Chassis

In phase three, our focus shifted to refining the chassis to meet specific operational objectives. A key feature in this design phase was the integration of axes extending from the drone. These axes play a crucial role in enabling the drone to pivot inside a gimbal, which is essential for its rolling movement, particularly when moving forward and backward on the ground.

To ensure these axes were not overly long and fragile, we added a reinforced border to the existing working chassis. This border serves as the point from which the axes protrude:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/86a92fe5-6ad9-4a01-bd2c-e88352f3560a" alt="R2D3-Drone Version 6"/>
</p>

### Gimbal

Instead of directly attaching the axes to the sphere, we connected them to a gimbal in order to achieve omnidirectional movement. This setup allows the drone to tilt sideways and maneuver with greater flexibility.

When the drone tilts, it simultaneously tilts the gimbal. This mechanism enables the gimbal to pivot within the sphere, mirroring the drone's movements:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/8cf45e3c-07f6-429b-a624-7acf31eea79a" alt="R2D3-Drone Gimbal"/>
</p>

### Sphere

In the final stage of our design, we focused on the sphere, which needed to align with our original vision yet incorporate practical modifications. One key requirement was having a solid section where the gimbal's axes would attach.

Another critical design aspect was making the sphere divisible. Without this feature, assembling the drone and gimbal inside the sphere would be impossible. To achieve this, we split the sphere into two halves. We used holes at the ends of one half and corresponding protrusions on the other half, allowing the two pieces to fit together around the drone and gimbal components:


<div align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/620c8475-08c8-4791-99f1-00aaba77e99d" alt="Female Half" width="250" height="250"/>
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/56e3c702-3c75-46c0-ba64-8311c4b2bbfc" alt="Male Half" width="250" height="250"/>
</div>

To ensure the sphere remained intact during operation, we intended to utilized the axis attachments to secure the halves with a screw. This not only kept the sphere from falling apart during use but also provided the flexibility to dismantle it when necessary, such as for maintenance or upgrades:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/3eb08f9b-0c64-4d1e-8232-81d97ae948bf" alt="R2D3-Drone Screw"/>
</p>


