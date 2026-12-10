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
Part of the reason the design wasn't iterated to meet spec was the time it took to learn how to do layout. The layout has the core op amp a the bottom, and routes far to the ESD protection network at the top.

![lo_full](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/layout_full.png "layout_full")

Matching was paramount for the differntial pair, and active load, so common centroid and interdigiting strategies were used. Better matching could be achieved by adding dummy layers (e.g dummy gate poly on the outer sides), but I was having enough trouble with DRC as it was.

![lo_core](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/layout_core.png "layout_core")

I aimed to arrange the layout fairly similar to how the schematic was drawn, probably not optimal but I needed a starting point.

### Differential Pair and Current Mirror
Both the differential pair and current mirror use an interdigited layout, with an attempt to make both designs follow a common centroid layout. Admittedly, the differential pair design was taken straight from these __[Texas A&M slides](https://people.engr.tamu.edu/spalermo/ecen474/lecture06_ee474_layout.pdf)__, but the current mirror was my own attempt. 

![lo_diff](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/layout_diff_cmirror.png "layout_pmos_devices")

### Active load
The active load layout was an attempt at "cross quadding" which is just a more specific type of common centroid design. If the spacing looks a bit strange, thats because I did this myself without knowledge of the minimum spacing rules (see Appendix A for why this was the case). Honestly matching wasn't too strict of a requirement here but it was still a good chance to learn this technique.

![lo_load](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/layout_active_load_cell.png "layout_load")

### Common Source Stage
The common source stage was just a simple interdigitised pattern, but the geometry allowed for a more involved body connection.

![lo_cs](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/layout_csstage.png "cs")

### ESD
I'm not going to present a close up on the ESD layout because it is not good practice. After frustrations of trying to get the __[PDK recommended layout](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_manual/drm_14_4_2.html)__ working, I resorted to stiching together standard cells in the spirit of better some ESD protection than none. 

### A Note on Capacitors
Capacitor choice also caused a lot of issues. With variant D of the gf180mcu PDK, you're essentially forced to use option B and therefore use higher metals for signal path as well. LVS simply does not extract option A layouts of capacitors. Additionally, LVS does not seem to extract any 1.5fF/um devices. Originally I had the capacitor as this variant, but the LVS insisted on trying to extract the 2fF/um variant resulting in mismatching capacitors. Below is an extract of the LVS back when I had the device set to 1.5fF/um.

![lvs_mim](https://github.com/shalindra-gunasekera/op_amp_lp_gf180/blob/main/src/docs/mimcap_pain.png "lvs_mim")

Additionally, any MOSCAPs designs come up with a mismatch flag even if the dimensions match. The SPICE generated netlist and the Klayout LVS seem to calculate these capacitances differently, which will result in slight differences in the calculated capacitances. LVS will flag the topology as matching but not the devices, but will ultimately pass. This seems like something you can ingore but it is nice to get all greens in the LVS...

## Appendix
### A - Useful Design Resources

For now just a list
- Any basic analog design book, I used Johns and Martin which probably isn't as rigourous as other books but great otherwise
- __[The PDK of course](https://gf180mcu-pdk.readthedocs.io/en/latest/physical_verification/design_man.html)__. Note that the bulk of the design rules (sections 7.X) are hidden from the table of contents, you'll need to search a particular layer to get the dimension rules.
- GmId slides and presentation by Boris Murmann
- R Baker' CMOS Circuit Design, Layout, and Simulation book and website, especially for exposure to indirect compensation, biasing strategies, and giving better context to the layouts seen in other resources.
- IC Mask Design by Christopher Saint and Judy Saint. Provides useful layout techniques but need an analog book to give more context (e.g there are no explicit designs on foundational blocks like diff pairs, you'll need Baker for that). Otherwise a very wholesome book with much encouragement scattered along the way.

### A - Layout Sketches
Just some paper sketches of layout planning, to emphasis how important and useful of a step simple paper drawings are.

## Final Notes
A detailed report of the design process will be released following submission of this project This readme is a bit of a rush job but will be updated eventually.
