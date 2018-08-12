# TEMPLATE: Flux Capacitor Array
***
**NOTE:** The sections documented on this page are meant only as a guide
***

<img src="https://images-na.ssl-images-amazon.com/images/I/71OpFg7VlBL._SY679_.jpg" width="200px" />

*The purpose of this part of the vehicle is roughly outlined here in a brief couple of sentence description.* 

The Flux Capacitor Array (FCA) is a rules-required system on the car that allows for transonic travel during the acceleration event. The FCA is required to be inside a high voltage enclosure, and must be carefully sized to comply with vehicle power limits. Connections to the FCA are made inside the [[Accumulator]].

## Project Links
[[Firmware repo]]

[[CAD files]]

## Relevant Rules
The FCA is required to be mounted in compliance with EV 12.5.2. It is important when designing harnessing for the FCA that HV cables be wired in accordance with EV 6.1.7.

## Design Considerations
Properly sizing the FCA is a challenging procedure. Check out these graphs and some equations here:
FCAs operate according to the following equation relating magnetic flux and electric charge:
`Q = delta Φ / <permettivity of free space>`

When designing for an FCA installation, be sure to consider the dielectric strength of your housing. The operation of higher-density FCAs involves proportionally higher electric fields, hence standard insulating enclosures may not meet isolation requirements.

## 2018 Design
This last year we experienced some difficulty calibrating our FCA. We used this part: [[12345-67-ND|broken]]. After performing the following sequence of tests, we were able to properly determine the flux offset. 

## 2017 Design
In the 2017-2018 rule set, the FCA was added as a required system. It caused a lot of mayhem and made the FMEA dozens of lines longer. However, overall performance was improved across the board in acceleration events.

## 2016 Design
According to the 2016 rule set, an FCA was not a rules-required device. We didn't see any successful implementations of it at Formula Hybrid that year, and only 1 team attempted one at Lincoln. 

## References
* Put links to reference material here or inline in your text, whichever is easier.