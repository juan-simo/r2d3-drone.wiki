## Overview
In this section, we outline the essential electronics components for assembling the drone. This includes a comprehensive list of parts, their specific characteristics, and respective prices. Additionally, we provide operation guidelines and connection schematics to facilitate the assembly process.

![falling](https://github.com/JSA02/r2d3-drone/assets/73278373/b53657ce-d888-41cc-95e1-911f321718c0)

### Note:
The components listed here represent the minimum recommended specifications. While some lower-end hardware might be compatible, it's important to adhere to these guidelines for optimal performance and reliability. 

## Index
* [Component List](#component-list)
* [Component operation](#component-operation)
    * [Energy supply](#energy-supply)
    * [Flight controller](#flight-controller)
    * [RC control system](#rc-control-system)
    * [Propulsion system](#propulsion-system)
* [Connection schematics](#connection-schematics)

## Component List

| Component       | Quantity | Features                                        | Price  | Link                                | Additional Info                                         |
|-----------------|----------|-------------------------------------------------|--------|-------------------------------------|---------------------------------------------------------|
| Brushless Motor | 4        | EachineMN2 205 2300KV, 3 to 5S, 25g, 5 inch     | 13.90€ | [Aerial Shop](https://www.aerial-shop.com/en/motors/544-eachine-mn2205-2300kv-for-wizard-x220.html) | This motor is quite old and may be difficult to find. Any similarly sized one may be suitable. |
| ESC             | 4        | MCU EFM8BB21F 16G 48Mhz, Dshort150/300/600, Oneshort125, Oneshort42, MultiShort | 17.50€ | [Novatronicec](https://novatronicec.com/index.php/product/mini-esc-20a-blheli-2-4s/) | Any +20A ESC will work with this setup. Adapt the amps if using a bigger battery. |
| Battery         | 1        | 1300mAh, 3 Cell / 11.1V, 45C Constant / 90C Burst, 147g, 72x35x27mm XT-60 | 9.91€  | [Hobby King](https://hobbyking.com/en_us/turnigy-nano-tech-1300mah-3s-45-90c-lipo-pack.html?___store=en_us) | This battery gives around 3-5 minutes of operation. Suitable for fun or prototyping. |
| Flight Controller| 1       | [Matek F722-SE](http://www.mateksys.com/downloads/F722-SE_Manual.pdf)                                   | 50€  | [Matek Systems](http://www.mateksys.com/?portfolio=f722-se) |                                                         |
| RC Controller   | 1        | Taranis Q X7, Quad Ball Bearing Gimbals, Receiver Match, Real-time Flight Data Logging | 100€ | [FrSky](https://www.frsky-rc.com/product/taranis-q-x7-2/) | Bought secondhand. Recommended for drone enthusiasts. A lower-end receiver is sufficient. |
| RC Receiver     | 1        | Ultra-light, 16 Channels, Full range, Signal Strength Indicator (RSSI) Alerts, OpenTx firmware | 20.95€ | [Maxter Drone](https://maxterdrone.com/es/receptores/730-frsky-xm-eu-version.html) | Extremely small, huge range. Highly recommended.|

The total price without. the expensive Tarain QX 7 RC emitter is: **185.51€**

## Component Operation

### Energy Supply

![lipo](https://github.com/JSA02/r2d3-drone/assets/73278373/17e9ff5d-42d9-40f2-b09c-ef9f3b5b79f1)

The **C Rate** of a battery indicates its discharge capability relative to its Ampere-hour (Ah) rating. It is a key factor in determining how quickly a battery can deliver its total charge. 

#### Calculations

1. **Battery Discharge Rate**: 
   - Formula: `Ah rating * C rate`
   - Calculation: `1.3Ah * 45C = 58.5A`
   - This means the battery can provide an average discharge of 58.5 Amps.

2. **Discharge Duration**: 
   - Formula: `60 minutes / C rate`
   - Calculation: `60 / 45 = 1.33 minutes`
   - The battery can sustain its average discharge rate for approximately 1.33 minutes.

3. **Average Current per ESC**: 
   - With four ESCs, the average current per ESC is `58.5A / 4 = 14.63A`.

4. **Peak Discharge Scenario**: 
   - At a peak discharge of 90C, the total discharge would be `1.3Ah * 90C = 117A`.
   - This results in `117A / 4 = 29.25A` per ESC, exceeding the ESCs' capacity and risking damage.

#### Practical Insights

- **Electronics Consumption**: Actual available current will be lower than calculated due to consumption by other electronic components.
- **Experimental Performance**: Despite theoretical risks, the drone operates efficiently in practice, indicating a well-designed power system that avoids reaching peak discharge under normal conditions.

#### Charging the batteries

We already owned a lipo charger. Any available one would be suitable, specially if it has cell balance features. 

### Flight controller

![board](https://github.com/JSA02/r2d3-drone/assets/73278373/62c99b28-c189-4644-baed-e94262acd8e6)

#### Power Distribution
- The selected flight controller includes an integrated power distribution board. 
- It can be directly connected to the battery via the dedicated pads on the board.

#### ESC Connection
- Each ESC can be connected directly to its respective pad located at the corners of the board.
- The signal cables from the ESCs should be connected to the signal section on the board.

#### RC Receiver Setup
- The RC receiver can be powered directly from the board, utilizing the 5V output.
- The data cable from the receiver, employing the SBUS protocol, should be connected to the `rx2` pin on the board.

### RC Control System

The most time-consuming aspect of this project was the initial phase, where we focused on establishing communication with the flight controller. A significant portion of our efforts was spent on trying to accurately receive information from the control sticks. Despite extensive testing, which included developing an ESP32 simulation of the receiver, we faced persistent challenges. The breakthrough came when we discovered that the RC receiver was faulty. Upon replacing it with a new one, the system started working flawlessly, marking a successful resolution to our initial challenges. Always check the electrical connections of your receiver!

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/f6f0db35-489d-45fa-aab8-c6f9bb736888)

#### 1. Flight Controller Connection
- The RC receiver connects to the flight controller and has three pins: two for power and one for serial data.
- It uses the [SBUS protocol](https://oscarliang.com/rc-protocols/), allowing direct soldering to a RX pin on the flight controller. This protocol allows for the transmission of data in 16 channels, although we will use only 6: the 4 inputs and the modes. 
- Detailed setup instructions will be provided in the configuration section.

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/d200a158-8584-4401-b188-e1ec5656a689)

#### 2. Binding with the Transmitter
- Binding is the process of creating a unique link between the receiver (FrSky XM+) and the transmitter (Taranis QX 7).
- Follow these steps for binding:
  1. Ensure both the receiver and transmitter are powered off.
  2. Press and hold the bind button on the receiver.
  3. While holding the bind button, power on the receiver.
  4. Put the Taranis QX 7 in bind mode (refer to the [Taranis QX 7 manual](https://www.frsky-rc.com/wp-content/uploads/Downloads/Manual/X7/X7-%20manual.pdf)).
  5. The receiver LED will indicate a successful bind.
  6. Exit bind mode on the transmitter and power cycle the receiver to complete the process.
- For a detailed guide, see [How to Bind with External FrSky XM/XM+ Receiver](https://support.betafpv.com/hc/en-us/articles/900003638066-How-to-Bind-with-External-Frsky-XM-XM-Receiver).
- For additional information, refer to the [FrSky XM+ Receiver manual](https://www.frsky-rc.com/wp-content/uploads/Downloads/Manual/XM%2B/XM%2B%20ACCESS%20-manual.pdf).

### Propulsion System

![imagen](https://github.com/JSA02/r2d3-drone/assets/73278373/04f4f72d-f446-4af5-807a-b9ae9c8a352e)

#### Motor Connection
- The motors come with three pins, which can be connected in any sequence to the corresponding three pins on the ESCs.
- Given the average battery output of 14.63A and a motor KV rating of 2300, the produced RPM (Revolutions Per Minute) can be calculated as follows:
  - RPM = KV rating * Battery Voltage
  - Assuming a 11.1V battery, RPM = 2300 KV * 11.1V = 25,530 RPM

#### ESC Operation
- ESCs modulate motor speed by transmitting pulses of varying lengths (PWM - Pulse Width Modulation).
- The ESCs in this setup do not support reversing the motor's rotation direction. 
- To achieve the correct rotation direction, the motor cables must be manually switched until the desired direction is attained.

#### Motor Rotation Direction
- Different motors on the drone need to rotate in opposite directions to ensure stable flight and maneuverability.
- This is crucial for balancing the torque produced by each motor and for controlling the drone's yaw (rotation about the vertical axis).
- Specific configurations for motor direction will be detailed in the flight controller configuration, within the software section.

In the modeling section, we detail the specifications of the custom propellers we have designed for this drone. Simply attach the CW or CCW version to the motor depending on the rotation direction. 

## Connection Schematics

![schematics](https://github.com/JSA02/r2d3-drone/assets/73278373/13bfe064-9032-4d50-abb2-1de10376b26c). 

This is a general setup, the connection of the ESCs and the RC receiver may vary slightly. For example, the ESCs may not have a telemetry cable. Please check thoroughly the connection manual of each component before powering things up!
