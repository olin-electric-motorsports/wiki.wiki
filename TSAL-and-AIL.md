# Tractive System Active Light (TSAL) and Accumulator Indicator Light (AIL)

<img src="https://raw.githubusercontent.com/olin-electric-motorsports/MK_III-Boards/master/boards/TSAL/TSAL_Highlight.jpg" width="200px" />

The purpose of the TSAL and AIL is to alert team members and competition personnel that high voltage is present on the vehicle side of the [[AIRs]]. This is to notify nearby engineers to take additional precautions when working near the car. The main difference between the two from an electrical standpoint is that the AIL must be directly powered by the [[Tractive System]] (TS) and must be integrated with the [[Accumulator]] such that it works whether or not it is mounted in the car. The TSAL is permanently mounted at the top of the main roll hoop as seen in the above picture and can be powered by the grounded low voltage ([[GLV | LV Electronics]]) system on the car.

## Project Links
* [Board repo](https://github.com/olin-electric-motorsports/MK_III-Boards/tree/master/boards/TSAL)
* [Schematic](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/TSAL/TSAL%20v2/TSAL%20PDFs/v2.1/Schematic.PNG)
* [PCB](https://github.com/olin-electric-motorsports/MK_III-Boards/blob/master/boards/TSAL/TSAL%20v2/TSAL%20PDFs/v2.1/PCB.PNG)

## [Relevant Rules](https://drive.google.com/drive/u/1/folders/1z96RQTZBSp463ke-1__0LbNCUVAmg4HF)
Rules for the TSAL can be found on pages 89 and 90.
Rules for the AIL can be found on page 79 under EV.3.2.7.

## Design Considerations
The FSAE rules define high voltage as any electric potential greater than 60V. Therefore, the TSAL and AIL circuits must detect the voltage present on the vehicle side of the [[AIRs]] and turn on or off when the voltage is above or below 60V respectively. In the past we have generally aimed for a threshold slightly below 60V to ensure the lights are on at 60V. Part of technical inspection includes placing a 60V potential across the [[tractive system]] to check the operation of the AIL.

## 2019 Design
The 2019 rules have changed such that the TSAL is required to be illuminated any time the low voltage system in the car is energized. When the TS voltage is at or below 60V the color must be green and the light should be on continuously. When the TS voltage is above 60V the color must be red and the light should flash continuously between 2Hz and 5Hz. The latter condition is consistent with previous requirements.

## 2018 Design
In 2018, the TSAL and AIL circuits were combined. This was made possible because we moved all boards with any high voltage into the [[Accumulator]].

The 2018 [design](https://raw.githubusercontent.com/olin-electric-motorsports/MK_III-Boards/master/boards/TSAL/TSAL%20v2/TSAL%20PDFs/v2.1/Schematic.PNG) consisted of a voltage divider whose node voltage was compared to a fixed voltage created by a step-down [linear regulator](https://github.com/olin-electric-motorsports/wiki/wiki/Voltage-Regulators). The output of this linear regulator was used as the supply voltage for an [operational amplifier](https://en.wikipedia.org/wiki/Operational_amplifier) (op-amp) which performed the comparison. The output of this op-amp was able to directly supply the [AIL](https://www.digikey.com/products/en?keywords=350-3143-ND) because it was a very low power [LED](https://en.wikipedia.org/wiki/Light-emitting_diode). Additionally, the output of this op-amp supplied an [opto-isolator](https://en.wikipedia.org/wiki/Opto-isolator) which controlled the low voltage power supplied to the [TSAL](https://d114hh0cykhyb0.cloudfront.net/pdfs/MSTRB-X-X+Mini+Strobe+LED.pdf). It is necessary to use some kind of isolation device in this stage to maintain electrical isolation between the TS and [[GLV | LV Electronics]].

The engineer on the 2018 Design was [Utsav Gupta](https://github.com/Utsav22G).

## 2017 Design
In 2017, the TSAL and AIL were two separate circuits.

The 2017 [TSAL design](https://github.com/ljordan51/PCBs/blob/master/TSAL_Rev1_Schematic.pdf) consisted of a [digital isolator](https://www.digikey.com/product-detail/en/analog-devices-inc/ADUM210N0BRIZ/ADUM210N0BRIZ-ND/6072295) which detected when high voltage was present and turned on the TSAL. It used two [Zener diodes](https://en.wikipedia.org/wiki/Zener_diode), one in parallel with the lower half of a voltage divider, to detect the TS voltage. This design resulted in relatively large current draws (~50mA) from the TS and therefore high power ratings on several of the components to prevent overheating.

The 2017 [AIL design](https://github.com/ljordan51/PCBs/blob/master/AILPrecharge_Rev1_Schematic.pdf) consisted of a linear regulator and a tuned combination of a Zener diode and a voltage divider to trigger a [MOSFET](https://en.wikipedia.org/wiki/MOSFET) which turned the AIL on. The final design turned on the AIL at approximately 40V. This circuit was pretty difficult to reproduce in future iterations.

The engineer on the 2017 Design was [Lucky Jordan](https://github.com/ljordan51). 

## References
None.