## Overview

In this section, we delve into the 3D printing process used for creating various components of the drone. We'll cover the general approach, specifics for each printed piece, the software utilized, and the total printing costs.

![3D Printing Process](https://github.com/JSA02/r2d3-drone/assets/73278373/14234bfd-1dec-4cd4-baf8-c8fbbd40c32c)

#### 3D Printer and Material
- Our primary 3D printer is the [Elegoo Neptune 4 Pro](https://www.elegoo.com/en-es/products/elegoo-neptune-4-pro-fdm-3d-printer).
- Material Used: **PLA (Polylactic Acid) 1.75mm caliber**
  - PLA is a biodegradable thermoplastic derived from renewable resources like cornstarch or sugarcane.
  - Known for its ease of use, PLA is a popular choice for 3D printing due to its low warping tendency and no need for a heated bed.
  - It's suitable for printing high-resolution parts and is often used for prototypes. We had a challenge: make a PLA drone!

Further details on the specific pieces printed, the software settings, and cost analysis will follow.

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/5f5c0f91-e78e-4c23-8556-90c21b43d3c3)

## Index
* [Software Settings](#software-settings)
* [Printing Process](#printing-process)
    * [Main Chassis](#main-chassis)
    * [Propellers](#propellers)
    * [Propeller Elevator](#propeller-elevator)
* [Cost Table](#cost-table)

## Software Settings

After creating STL files using FreeCAD, we used Ultimaker Cura v4.13 for slicing and generating the G-code for each component. Our standard software settings, unless specified otherwise, are as follows:

1. **Layer Height**: 0.15mm - This setting determines the thickness of each layer of the print, balancing resolution and print time.
2. **Wall Thickness**: 1mm - This impacts the strength and weight of the printed parts.
3. **Infill**: 10% Grid - This setting controls the density of the material inside the print, offering a balance between strength and material usage.
4. **Material Temperatures**: 
   - Nozzle: 225ºC 
   - Bed: 60ºC
   - These temperatures are optimized for PLA material to ensure proper adhesion and layer bonding.
5. **Travel Speed**: 60 mm/s - This is the speed at which the printer head moves when not extruding material.
6. **Supports**: 
   - When needed, everywhere 
   - Support Angle: 50º 
   - Pattern: Zig Zag
   - Supports are crucial for overhanging parts to maintain structure during printing.

These settings are a baseline for our 3D printing processes and may be adjusted based on specific requirements of individual components.

## Printing Process

#### Initial Setup and Calibration
- Our experience with the printer was notably smooth.
- The printer was almost ready to use right out of the box, requiring only minimal initial calibration.
- The key setup step was inputting the printer's dimensions into the slicing software.

#### Overcoming Adhesion Issues
- During the initial printing stages, we encountered issues with part adhesion.
- To address this, we reduced the printing speed, which significantly improved adhesion.
- For the final version of the model, we applied hairspray to the print bed. This enhanced adhesion and is a technique we recommend considering early in the printing process.

### Main Chassis

This was the most time consuming piece both to design and print, mainly because all the details and considerations (mainly flight controller and motor screws sizes). This is the printing setup we took with the piece:

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/673d9e9f-2b1c-447e-bd1e-22cc8818c03c)

This piece takes quite some time to print due to the need of so many supports. We are studying breaking up the piece in parts (probably a detached battery holder) to improve modularity and reduce printing times. 

### Propellers

Propellers are essential components in drone mechanics, differentiated into two types: Clockwise (CW) and Counter-Clockwise (CCW). In our design, we opted for an infill of 100% and a layer height of 0.1 mm. This choice was driven by the need for the propellers to withstand significantly higher forces. We broke quite a few in the initial testing because of this!

![Propeller Image](https://github.com/JSA02/r2d3-drone/assets/73278373/f2c01179-f36a-4379-a84a-f3fbcb555217)

## Propeller Elevator

During flight tests, we observed that some propellers were looser than others, leading to contact with the drone's chassis and subsequent turbulence. To address this, we designed a straightforward propeller elevator.

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/9215e772-e63f-4657-80a2-8d44d3ecd5a8)

## Scale Model

As explained in other sections, we encountered limitations with the printer size, preventing us from completing the final phase as initially planned. To address this, we opted to create a scaled-down version of the model, sized at 40% of the original dimensions, primarily for demonstration purposes. While most components were produced following standard procedures, special attention was required for printing the protective sphere. We used an infill of 80% with triangular pattern to improve robustness and used tree supports, saving time and materials. 
 
![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/6fe570d3-7bab-43ae-a764-8e90822afcc3)

## Cost Table

| Component       | Time     | Grams of Plastic | Quantity | Price (€) |
|-----------------|----------|------------------|----------|-----------|
| Main Chassis    | 8h 6m    | 92               | 1        | 1.84      |
| CW Prop         | 2h 17m   | 13               | 2        | 0.52      |
| CCW Prop        | 2h 17m   | 13               | 2        | 0.52      |
| Prop Elevators  | 4min     | 0                | 4        | 0.00      |
| **Total**       | **17h 30m** | **144**      | 6        | **2.88**  |

*Note: Total time and price are calculated based on the sum of individual components. Price per gram of plastic is calculated at €0.02, as 1000 grams cost around €20.*



