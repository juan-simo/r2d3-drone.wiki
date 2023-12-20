## Overview

This section provides an in-depth look at the assembly process of our drone. Covering phases one, two, and the planned approach for phase three.

![Assemble](https://github.com/JSA02/r2d3-drone/assets/40263997/d4ac89a1-a646-430a-bd3d-a7b3e38e6364)

## Index
* [Phase One](#phase-one)
* [Phase Two](#phase-two)
    * [2.1](#2.1)
    * [2.2](#2.2)
    * [2.3](#2.3)
* [Phase Three](#phase-three)


## Phase One

In phase one, our primary task was to integrate the electronics into an existing chassis. This involved soldering and secure mounting of all electronic components. The focus was on creating a stable and functional foundation for the drone, ensuring that all electrical connections were robust and reliable.

Addembling process:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/e07b0c74-e4ac-4423-8f5f-9bec2e6a657d" alt="r2d3-drone phase 1 process"
</p>

Result:


<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/fb7279be-5743-472b-b887-7f023932600c" alt="r2d3-drone phase 1 result"
</p>


For more details on the specific electronics used and their configuration, visit our [Electronics section](https://github.com/JSA02/r2d3-drone/wiki/Electronics).

## Phase Two

In phase two, we delved into the practical aspect of assembling the drone using different 3D-printed chassis designs. This phase was marked by iterative experimentation, where we assembled the drone three times, each with a distinct chassis version. These iterations were crucial in understanding the nuances of each design and how they impacted the overall functionality of the drone.

To provide a comprehensive view of these assemblies, we have documented each version in detail. You can explore the various chassis designs in our [Modeling section](https://github.com/JSA02/r2d3-drone/wiki/Modeling).


### 2.1

In a playful homage to Star Wars, we named our first assembly attempt the "Fiso Milenario". The "Fiso Milenario" was distinctive because it was largely held together by tape. 

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/bce5cd0c-853b-433f-ae1b-fcff71106e86" alt="r2d3-drone phase 2.1 result"
</p>

The "Fiso Milenario" assembly utilized our second printed chassis version. Through this assembly, we identified the necessity of a lid and the importance of strategically placed holes for securing the motors. For a more detailed explanation of these changes, please refer to our [Modeling section](https://github.com/JSA02/r2d3-drone/wiki/Modeling).

### 2.2

For our second assembly attempt, we implemented updates to the chassis and used larger propellers. The changes in propeller size can be observed in the comparison of our [Modeling page](https://github.com/JSA02/r2d3-drone/wiki/Modeling).

Here is the result of this second assembly attempt:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/20ebb2cb-b67d-4555-a7a9-e7bb41e9563b" alt="r2d3-drone phase 2.2 result"
</p>

This version, which was almost named "Bright Star," unfortunately did not last long enough to earn its name officially. It crashed during its maiden flight, resulting in significant damage to the chassis.

We produced a second version of this assembly, but faced a new challenge: the propellers exploded before the drone could achieve flight. This incident highlighted two critical factors: the need for stronger propellers and the importance of continuous testing and refinement in our design process.

### 2.3

Despite the ideal scenario of having access to higher-grade materials for the propellers, we persevered with our PLA printed designs. Learning from our previous experiences, we made a significant adjustment: this time, we opted for a 100% infill in the printing process. This change significantly enhanced the strength and durability of the propellers, a crucial factor that contributed to the success of our working model.

Here is the final result — the R2D3-Drone in its fully assembled form:


### Phase Three

Even though this phase is not printed, this is the process anyone with the capability of printing our 40 cm of diameter half sphere should do Every piece can be found in the [Tests](https://github.com/JSA02/r2d3-drone/tree/main/hw/tests) section of the git:

First, print the chassis v6:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/8ca3fece-b901-47d2-9928-3b5609e2097c" alt="r2d3-drone chassis v6"
</p>

Second, place the axis on the chassis (only one hole should fit):

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/36e322ca-5108-409c-a74a-9c0decc666dc" alt="r2d3-drone chassis-axis"
</p>

Third, place the gimball arround it and use a screw (anyone thin enough and between 2-4 cm long) to secure it to the axises. Make sure the protuberances of the gimbal are perpendicular to the chassis-gimbal axis:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/30c6a2c2-4020-4849-a65e-50764fbc472e" alt="r2d3-drone chassis-gimbal"
</p>

Fourth, repeat the second step, this time with the gimbal:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/1db9943d-5fcf-466c-9410-91dcafdc4d35" alt="r2d3-drone gimbal-axis"
</p>
 
Five, assemble the sphere arround it, and similarly than in step 3 use screws of your choice to fix it to the gimbal axis:

<p align="center">
  <img src="https://github.com/JSA02/r2d3-drone/assets/40263997/d128602e-5d80-4ca2-81a7-db582fbc8a66" alt="r2d3-drone gimbal-sphere"
</p>






