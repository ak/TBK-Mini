# TBK Mini, enclosed

A fully enclosed remix of the [TBK Mini](https://github.com/Bastardkb/TBK-Mini) split keyboard case, adapted for SU120 per-switch PCBs.

![](pics/6.jpg)

# What's different from the original

- Side walls, thumb cluster and the gaps between key columns are closed, with smooth surfaces inside and out
- Each switch sits on its own [SU120](#switch-pcbs) PCB instead of the flexible plate and thumb cluster PCBs
- Four pilot holes per key hold each PCB with M1.4 screws
- 2.5 mm hole in the side wall to reach the reset button
- Case is 1 mm taller at the bottom

This version has no per-key RGB.

# Switch PCBs

The PCBs come from the [su120-keyboard](https://github.com/e3w2q/su120-keyboard) project by e3w2q. This build uses the stripped-down version by kissetfall, made to be easier to use in Dactyl Manuform builds.

To order them, send the [gerber files](https://github.com/kissetfall/su120-keyboard/releases/tag/gerber) to a PCB manufacturer.

File any break-off tabs flush with the PCB edges, because the PCBs have little room to spare.

# Print the case

- Case: [case_filled_v1.stl](files/case_filled_v1.stl). Print it once as is and once mirrored for the other half.
- Bottom plate: the original [plate_flush_v1_v2.stl](files/plate_flush_v1_v2.stl) fits. Mirror it for the other half too.
- Controller adapter: [pro_micro_v1.stl](files/adapters/pro_micro_v1.stl) holds a Pro Micro size controller and the audio jack, with openings for the USB port and jack. It is held by two of the case screws. Mirror it for the other half too.

# Build guide

1. Solder the diodes and hotswap sockets to the PCBs.
2. Put each PCB in from the open bottom and fix it with at least two M1.4x5mm screws.
3. Wire the rows and columns underneath.
4. Fit the controller and audio jack in the adapter, then connect them and the reset button.

For general steps such as the screw inserts and firmware, see the [Bastard Keyboards docs](https://docs.bastardkb.com). The TBK Mini follows the Skeletyl guide there.

# Credits

- Original TBK Mini by [Bastard Keyboards](https://bastardkb.com/): https://github.com/Bastardkb/TBK-Mini
- Inspired by the [Cygnus](https://github.com/juhakaup/keyboards) keyboard by juhakaup
- Original SU120 PCB by [e3w2q](https://github.com/e3w2q/su120-keyboard)
- Stripped-down SU120 PCB used in this build by [kissetfall](https://github.com/kissetfall/su120-keyboard)

This is an unofficial remix. Please report problems with it here, not to Bastard Keyboards.

# License

Like the original, this work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). The case has been changed from the original as described above.
