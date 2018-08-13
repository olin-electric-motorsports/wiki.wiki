# Tractive System Active Light (TSAL) and Accumulator Indicator Light (AIL)

<img src="https://raw.githubusercontent.com/olin-electric-motorsports/MK_III-Boards/master/boards/TSAL/TSAL_Highlight.jpg" width="200px" />

The purpose of the TSAL and AIL is to alert team members and competition personnel that high voltage is present on the vehicle side of the [[AIRs]]. This is to notify nearby engineers to take additional precautions when working near the car. The main difference between the two from an electrical standpoint is that the AIL must be directly powered by the [[Tractive System]] (TS) and must be integrated with the [[Accumulator]] such that it works whether or not it is mounted in the car. The TSAL is permanently mounted at the top of the main roll hoop as seen in the above picture and can be powered by the low voltage ([LV](https://github.com/olin-electric-motorsports/wiki/wiki/LV-Electronics)) system on the car.

## Project Links
* [Board repo](https://github.com/olin-electric-motorsports/MK_III-Boards/tree/master/boards/TSAL)
* [Schematic](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/TSAL/TSAL%20v2/TSAL%20PDFs/v2.1/Schematic.PNG)
* [PCB](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/TSAL/TSAL%20v2/TSAL%20PDFs/v2.1/PCB.PNG)

## [Relevant Rules](https://drive.google.com/drive/u/1/folders/1z96RQTZBSp463ke-1__0LbNCUVAmg4HF)
Rules for the TSAL can be found on pages 89 and 90.
Rules for the AIL can be found on page 79 under EV.3.2.7.

## Design Considerations
The FSAE rules define high voltage as any electric potential greater than or equal to 60V. Therefore, the TSAL and AIL circuits must detect the voltage present on the vehicle side of the [[AIRs]] and turn on or off when the voltage is above or below 60V respectively. In the past we have generally aimed for a threshold slightly below 60V to ensure the lights are on at 60V. Part of technical inspection includes placing a 60V potential across the [[tractive system]] to check the operation of the AIL.

## 2018 Design
 

## 2017 Design


## 2016 Design


## References
