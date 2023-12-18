## Overview
This section is dedicated to guiding you through the configuration process for the drone's software components, ensuring your drone is ready for flight. We will outline the specific firmware utilized and provide step-by-step instructions for its installation.

![Drone Configuration Image](https://github.com/JSA02/r2d3-drone/assets/73278373/02fb04cf-9ba5-4843-96a2-ea87014b135b)

## Index
* [Software Installation](#software-installation)
    * [BetaFlight](#betaflight)
    * [RC Control](#rc-control)
* [Flight Controller Configuration](#flight-controller-configuration)

## Software Installation

The drone comprises three critical components requiring software configuration:

1. **Flight Controller**
2. **RC Receiver**
3. **RC Emitter**

To begin, download the configuration programs for each component and flash them with the appropriate firmware versions. We have included the necessary software in the `fw` folder. Specific version details will be provided in the subsequent sections.

### BetaFlight

Betaflight is the preferred firmware for drones of this type. Follow these steps to install it:

1. **Download the Configurator**: 
   Visit [Betaflight's official website](https://betaflight.com/) and download the latest version of the Betaflight Configurator.

2. **Flash the Firmware**:
   After downloading, open the Betaflight Configurator and go to the firmware installation section. Select the target board for your drone. For our specific model, we chose `MATEKF722SE`.

3. **Initial Setup**:
   Once flashed, the flight controller is preliminarily set up. Detailed configuration of the controller will be addressed later in this guide.

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/1b563d7d-ab84-4d80-9bbb-41ee938ad0cd)

By completing these steps, your flight controller should be operational and ready for further configuration.

### RC Control

This section addresses an optional but sometimes necessary step in setting up your drone's remote control components. It's important to note that this step might not be required for everyone, as RC emitters and receivers usually come pre-flashed and are ready to use right out of the box. However, in our case, we encountered a problem with a malfunctioning RC Receiver. To troubleshoot this issue and rule out firmware-related problems, we decided to re-flash the firmware of both the RC Emitter and the Receiver.

#### Understanding the Firmware Components
The firmware for these RC components is divided into three distinct parts:
1. **RC Emitter Operating System**: This is the foundational software that runs on your RC Emitter.
2. **RC Emitter Firmware**: This firmware specifically handles the communication and control functionalities of the RC Emitter.
3. **RC Receiver Firmware**: Similar to the Emitter firmware, this is tailored for the RC Receiver, ensuring it correctly interprets and responds to signals from the Emitter.

#### Flashing OpenTX into the Taranis

To install the emitter OS, you'll need a single piece of software: OpenTX Companion. This versatile tool is designed to assist in configuring and updating the software of RC devices that support the OpenTX framework. 

- **Downloading OpenTX Companion**: To get started, visit the [OpenTX official website](https://www.open-tx.org/) and download the latest version of OpenTX Companion.

- **Performing the Update**: After installing OpenTX Companion, connect your RC Emitter to your computer and use the software to flash the new OS. The process for the RC Receiver may vary slightly, depending on the specific model and its compatibility with OpenTX.

You can find a tutorial of the process [here](https://www.youtube.com/watch?v=dJ4dSKjrLxk)

#### Flashing the emitter and receiver firmwares 

#### Guidance from an Expert Source

To ensure the accurate and safe updating of our RC receiver and emitter firmware, we turned to a highly detailed [tuttorial](https://www.youtube.com/watch?v=5Em2TBc5V9Y). This tutorial, a goldmine of information, provided step-by-step instructions on how to correctly load the firmware onto the Taranis RC systems. We found this resource invaluable in guiding us through the process and recommend it for anyone undertaking similar firmware updates.

#### Firmware Selection and Download

For the receiver, we used this specific firmware version: [XM+ ACCST 2.1.0 LBT Firmware](https://github.com/JSA02/r2d3-drone/blob/main/fw/FW-XM-XMP-v2.1.0/FW-XM-XMP-2.1.0/XM%2B_ACCST_2.1.0_LBT.frk). Similarly, for the internal emitter of the Taranis, we selected this firmware: [XJT ACCST 2.1.0 LBT Firmware](https://github.com/JSA02/r2d3-drone/blob/main/fw/FW-XJT-v2.1.0/XJT_ACCST_2.1.0_LBT.frk). It is crucial to choose the right version based on your geographical location: the FCC version is suitable for America, while the LBT version is designed for Europe.

#### Importance of Correct Connection

A critical aspect of this process is ensuring that the cables of the receiver are connected to the correct pins in the receiver. A faulty connection can lead to incomplete or incorrect firmware loading, potentially causing operational issues with the RC components. Therefore, we advise taking extra care during this step to confirm that all connections are correct and stable.

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/a2831a16-ac81-429b-a746-b620a07bffb7)

## Flight Controller Configuration

Configuring the drone's flight controller involved a series of critical steps:

1. **Port Configuration**: 

![Port Configuration Image](https://github.com/JSA02/r2d3-drone/assets/73278373/4ceaa89c-6dfb-4540-b507-130c791aefaa)

We established the physical port connection on the board for the receiver, utilizing SBUS for communication ([Understanding RC Protocols](https://oscarliang.com/rc-protocols/)).

2. **Board Orientation Adjustment**: 

![Board Orientation Image](https://github.com/JSA02/r2d3-drone/assets/73278373/50b32c61-3369-48c7-bd8f-ab9a3947eeda)

Due to spatial constraints, our board was positioned unconventionally. We adjusted by simply rotating it for optimal alignment.

3. **Stick Testing and Protocol Selection**: 

![Stick Testing Image](https://github.com/JSA02/r2d3-drone/assets/73278373/b44f90f9-a5e2-449d-a7c3-656ec695bd46)

This step involved verifying the stick inputs and selecting the appropriate communication protocol.

4. **Motor Direction Setup and Testing**: 

![Motor Direction Setup Image](https://github.com/JSA02/r2d3-drone/assets/73278373/5b6b83c8-7b3a-4df7-b481-b396ea823ee8)

By activating the "Reorder Motors" button with the battery connected, a configuration wizard was launched. This allowed us to identify each motor, ensuring correct placement and rotational direction. Please be aware, this must not be activated with the props!!

We activated it with the props trying to loosen a screw. Did not work, don't try anything with the props on. 
