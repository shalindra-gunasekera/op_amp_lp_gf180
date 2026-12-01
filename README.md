# Low Power Op Amp Design in Global Foundaries 180nm Process

**I want to make it very clear that this projects is anything but exemplar. Although the device works in simulation, many of the design choices were not wise. If anything, this repo should act as an account of a first time design.**

The aim of this project was to design a low power operational amplifier for tapeout on a MPW run by wafer.space . To build on op amps designed in coursework, I aimed to increase the difficulty in three main ways

1. As the design is aimed for low power applications, this called for **design via the gm/Id method**
2. Improved frequency metrics using the __[indirect compensation method](https://cmosedu.com/cmos1/bad_design/bad_design3/bad_design_3.htm)__ .
3. Implement internal biasing, so the circuitry could bias itself from VDD.

Due to lack of time, the biasing circuit was not layed out :(

## Specs
| --- | --- | --- |
| Metric | Target | Simulation |
| --- | --- | --- |
| Supply (V) | 3v3 | - |
| --- | --- | --- |
| GBW (MHz) | 1 | 5.6 |
| --- | --- | --- |
| SR (V/us) | >2 | - |
| --- | --- | --- |
| Vos (i.r, mV) | 2 | 11 |
| --- | --- | --- |
| Pwr. con (uW) | 100 | --- |
| --- | --- | --- |

All for nominal load capacitance of 10pF.

A detailed report of the design process will be released following submission of this project This readme is a bit of a rush job but will be updated eventually.
