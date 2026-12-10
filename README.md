# Low Power Op Amp Design in Global Foundaries 180nm Process

**I want to make it very clear that this projects is anything but exemplar. Although the device works in simulation, many of the design choices were not wise. If anything, this repo should act as an account of a first time design.**

The aim of this project was to design a low power operational amplifier for tapeout on a MPW run by wafer.space . To build on op amps designed in coursework, I aimed to increase the difficulty in three main ways

1. As the design is aimed for low power applications, this called for **design via the gm/Id method**
2. Improved frequency metrics using the __[indirect compensation method](https://cmosedu.com/cmos1/bad_design/bad_design3/bad_design_3.htm)__ .
3. Implement internal biasing, so the circuitry could bias itself from VDD.

Due to lack of time, the biasing circuit was not layed out, and the base op amp design was not iterated upon :(

## Specs $^1$
| Metric | Target | Simulation |
| --- | --- | --- |
| Supply (V) | 3v3 | - |
| GBW (MHz) | 1 | 5.6 |
| SR (V/us) | >2 | - |
| Vos $^2$ (mV) | 2 | 11 |
| Pwr. con (uW) $^3$ | 100 | - |

1. All for nominal load capacitance of 10pF.
2. Vos is input refered. And yes the design got nowhere near this...
3. Power consumption, not including biasing circuitry. Target with biasing circuitry is 250 $\mu W$ .

## Design

### Core OTA
Width choices coming soon. I am also aware that the 'cascode' active current mirror load may not have been the best choice for a load. More to come on this soon.
![ota_schem](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/op_amp_module.png "OTA schematic")

### ESD network
I am well aware that this ESD network is likely insufficient, but design of the ESD network risked this project becoming design of said network, with an op amp on the side.
![esd cell](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/esd_demo.png "ESD Network")

### Modified Beta Multiplier
This circuit is from chapter 20.1 of Baker's CMOS book, a great resource on biasing circuits. The $ \frac{W}{L} $ ratios were teaked until the target bias current was achived.
![current source](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/beta_mul_SC_module.png "Current Source")

## Simulation and Results
Simulations presented here are for the design submitted for tapeout. The performance metrics aren't great but they are workable. 

### Testbench
Likely that this image will be too small. The actual results use an ideal biasing voltage rather than the beta multiplier subcircuit.
![tb](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/op_beta_tb.png "Testbench")

### Open Loop Gain
Although not explicitly stated in the specs, a target open loop gain of 60dB (1000) was introduced in order to derive a target $g_m$ for the differential pair and common source output transistor. Taking the gradient of the voltage transfer characteristics (VTC), the open loop gain reached a maximum of approximately 800

![Aol](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/Aol.png "Aol")

### DC offset
The input-refered DC voltage was determiend from the VTC, a horizontal blue line indicating $ \frac{V_{DD}}{2} $ . 

![DC](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/dc_transfer_with_offset.png "DC")

The input referred offset was found to be +15.83mV. This is suspected to be a result of combining the gmId method with square law sizing for the biasing transistors - though typical sizing guidelines to minimise systematic offset were used, the key transistors were chosen to work in weak-to-moderate inversion.

### AC response
The test circuit has the device in a non inverting configuration for AC simulations, with variable gain of 101 (red), 11(blue), and 2 (orange).

The magnitude response was promising until lower gains were reached. The peak for the low gain configuration is a typical signature of inadequate compensation, and is an indicator that the dominant pole does not pull the frequency response back far enough.
![mag](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/freq_init.png "mag")

A phase response confirms the insufficient compensation for the lower gain configurations. The two higher gains bost amplifier phase margins of 50 degrees, while the lowest gain configuration hovers around 45 degrees.
![ph](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/phase_init.png "phase")

**A note on compensation** - I accidently worked off the phase margin of the op amp opposed to the loop gain response. I also did realise at the time why a phase margin of 45 degrees was poor until after tapeout submission.

### Transient Demonstration
A demonstration of the amplifier with a sinusoidal input and configured for a gain of 11. Appears to preserve sinusoid quite well, could be confirmed with distortion simulations.

![ph](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/tran_sine_non_inv_Av11.png "phase")

### Slew Rate Estimate
An asymmetric slew rate is observed, likely related to the same design fault resulting in high systematic offset.

![SR](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/SR.png "slew")
The positive slew rate was found to be 0.556V/us and the negative slew rate was -8.8V/us, only the latter meeting spec.


## Layout
Part of the reason the design wasn't iterated to meet spec was the time it took to learn how to do layout. 

## Appendix
### A - Useful Design Resources

For now just a list
- Any basic analog design book, I used Johns and Martin which probably isn't as rigourous as other books but great otherwise
- __[The PDK of course](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_man.html)__. Note that the bulk of the design rules (sections 7.X) are hidden from the table of contents, you'll need to search a particular layer to get the dimension rules.v
- GmId slides and presentation by Boris Murmann
- R Baker' CMOS Circuit Design, Layout, and Simulation book and website, especially for exposure to indirect compensation, biasing strategies, and giving better context to the layouts seen in other resources.
- IC Mask Design by Christopher Saint and Judy Saint. Provides useful layout techniques but need an analog book to give more context (e.g there are no explicit designs on foundational blocks like diff pairs, you'll need Baker for that). Otherwise a very wholesome book with much encouragement scattered along the way.

## Final Notes
A detailed report of the design process will be released following submission of this project This readme is a bit of a rush job but will be updated eventually.
