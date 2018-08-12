# Voltage Regulators

<img src="http://www.ti.com/graphics/folders/partimages/TPS561201.jpg" width="200px" />

Many electronic devices including microcontrollers and most ICs run on a lower maximum voltage than is practical to supply. Some typical power supply rails for these devices include 5V, 3.3V and 1.8V. You'll often see the latter two referred to as 3V3 and 1V8 to avoid using the decimal point. In our case and in industry, it's very common to see power supplies and/or batteries that nominally supply 12, 24 or some other higher voltage. Therefore, it's necessary to downregulate that higher voltage through some kind of voltage regulator.

## Project Links
[[Firmware repo]]

[[CAD files]]

## Relevant Rules
There are not rules that control the use of voltage regulators.

## Design Considerations
There are two main kinds of voltage regulators you'll encounter on formula: [linear regulators](https://en.wikipedia.org/wiki/Linear_regulator) and [switching regulators](https://en.wikipedia.org/wiki/Switched-mode_power_supply). You'll often hear our linear regulators referred to as [LDOs](https://en.wikipedia.org/wiki/Low-dropout_regulator) which are in a subcategory of linear regulators. In our case, we use a type of switching regulator called a [buck converter](https://en.wikipedia.org/wiki/Buck_converter). The trade-offs between switching and linear regulators are power and noise. Switching regulators tend to be more noisy as they turn the power supply on and off and use an LC (inductor-capacitor) filter to smooth it out. Linear regulators tend to use more power as they constantly keep the power supply connected and waste the extra power as heat.

When using a buck converter, it's critical to review the manufacturer's datasheet and application notes in order to create a low-noise design. Passive component choice and PCB (printed circuit board) layout are very critical to achieving the noise levels promised by the manufacturer.

## 2019 Design
In 2019, we are exploring improving our output voltage ripple. You'll often hear this referred to as Vpp ([voltage-peak-to-peak](https://whatis.techtarget.com/definition/peak-to-peak-pk-pk)). It tends to be evaluated as a percentage of your output voltage. In 2018, we saw a Vpp of almost 400mV, nearly 10% of our output voltage which was nominally 5V. According to the manufacturer, we should see something closer to 25mV Vpp, about 0.5%.



## 2018 Design
In 2018, we switched to the 1A output current version of the buck converter we used the previous year. 

## 2017 Design
In the 2017-2018 rule set, the FCA was added as a required system. It caused a lot of mayhem and made the FMEA dozens of lines longer. However, overall performance was improved across the board in acceleration events.

## 2016 Design
According to the 2016 rule set, an FCA was not a rules-required device. We didn't see any successful implementations of it at Formula Hybrid that year, and only 1 team attempted one at Lincoln. 

## References
[Datasheet](http://www.ti.com/lit/ds/symlink/tps561201.pdf)

[Layout Application Note](http://www.ti.com/lit/an/slva922/slva922.pdf)