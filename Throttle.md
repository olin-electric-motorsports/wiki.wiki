# Throttle

### Resources
* [Board repo](https://github.com/olin-electric-motorsports/MK_III-Boards/tree/master/boards/throttle-steering)
* [Schematic](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/throttle-steering/Rev2/Schematic.pdf)
* [PCB](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/throttle-steering/Rev2/PCB.pdf)
* [Code](https://github.com/olin-electric-motorsports/MK_III-Code/blob/master/boards/Throttle/throttle.c)

## Overview
The throttle at its simplest is a measure of pedal travel sent directly to the motor controller after the appropriate safety checks have been made. The way we do all of that is laid out for us pretty clearly in the rules...

## [Rules](https://drive.google.com/drive/u/1/folders/1z96RQTZBSp463ke-1__0LbNCUVAmg4HF)
Rules for the throttle, or the Accelerator Pedal Position Sensor (APPS), can be found on pages 52, 53, 77 and 78.

## Design Considerations
The FSAE rules state that there must be two sensors to measure throttle travel with two independent amplification gains (such that if there was a short somewhere the two would only agree on 0). When choosing the amplification the designer must be cognizant of the theoretical and actual range of the potentiometers measuring the throttle so that the amplification never rails to either 5V or 0V. When choosing the potentiometers, both the mechanical and electrical designer must prioritize consistency and resolution to ensure long-term viability and ease of use. (TALK ABOUT MAPPING)

## 2019 Design

## 2018 Design
### RE: Corey Cochran-Lepiz
In an effort to tackle some of the issues that we had with the throttle during low velocities we bought a couple fairly expensive linear potentiometers. Minimal changes were made from the 2017 circuit aside from the gains being changed to 1 and 1.25. The board was located in the dashboard-left enclosure. 

## 2017 Design
### RE: Maggie & Byron
The throttle for this car has known to be jittery and inconsistent at low speeds. This years' design started with two finicky rotary potentiometers that made design down the line a lot more difficult than intended. To make up for that the embedded software designer had to compensate in code. This board was located in the throttle enclosure near the nose of the vehicle.

