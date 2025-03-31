# The Development of the MISRC 


Starting in 2023 as an attempt to make a middle ground future evolution platform begain in earnest to replace the existing Domesday Duplicator (DdD) and CX Card based Clockgen workflow. Aimed at USB 3.0 use, the MISRC has gone through several revisions of hardware and software iteration updates and changes over the last couple of years, funded and tested entirely by community members it's a slow cycle but one that makes major improvements on every change.

Formerly called `adc_usb3` and or nicknamed `SMIRF` - Simultaneous Multi Input RF Capture. - [DD86 Discord History Notes](https://discord.com/channels/665557267189334046/676084498097766451/1176979162536366111) the final working name ended up as MISRC - Multiple Input Simultaneous RF Capture. 


# Visual History


## Production Versions

| Revision        | Image                                                                                                                 | Notes                                                                                                |
| --------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1.0 or 0.0.6    | <img src="assets/images/Hardware/MISRC-v0.0.5-Transparent-Hand-Soldered.png" width="500" height="">                   | Base development version. - (Nov 2023)                                                               |
| 1.5             | <img src="assets/images/Hardware/MISRC_v1.5_Tansparnt_Sony_ILCE-7RM3_2024.06.07_14.30.14.png" width="500" height="">  | Updated BOM and BNC/SMA pads for RF inputs.                                                          |
| 1.5 + Tang Nano | <img src="assets/images/Hardware/Sony_ILCE-7RM3_2024.10.21_03.14.08-Small.png" width="500" height="">                 | FX3 Now replaced for the Tang Nano 20k + MS2130 workflow. -  (Oct 2024)                              |
| 1.5a            | <img src="assets/images/Hardware/Sony_ILCE-7RM3_2024.10.21_03.14.08-Small.png" width="500" height="">                 | PCB routing updated, bigger crystal package for driving audio, SMA changed to generic -  (Feb 2025)  |
| 2.0             | Not yet confirmed                                                                                                     | 4 layer PCB, redesigned board, intergrated 2x PCM1802 with 4x RCA inputs for audio (Mar 2025)        |

> Image Credit, 1.0 Stefan O, 1.5 Harry Munday


## Development Prototypes (not in production)


| Revision        | Image                                                                                                                 | Notes                                                                                                |
| --------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 2.0             | <img src="assets/images/Hardware/MISRC_v2.0_Frontside_27.04.2024.jpeg" width="500" height="">                         | Added 1x PCM1802 and 2x RCA for L/R audio inputs DIPs modifyed.                                      |
| 2.1             | <img src="assets/images/Hardware/MISRC_v2.1_Topside_2024_07_09_at_22.23.07.png" width="500" height="">                | Added 2x PCM1802 and 4x RCA for duel L/R audio inputs, DIPS restored to orignal to confrom PCB size. |

> Image Credit, 2.0 Peppi001, 2.1 dhw


## The Data 


The MISRC unlike the DdD uses 2x 12-bit ADCs

2-bits for latching

6 AUX bits intended for upto 4x 24-bit 48khz PCM audio from ICs added externally or via direct PCB implementation (see V2.0/V2.1 prototypes or offical versions)  


## FX3 & Sigronk 


Originally the plan was to use the already well-developed FX3 platform (which is utterly painful) and then use that to take the 32-bits of word data.


## Tang Nano 20k


The Tang Nano will not repeat any received data. The tang nano has two independent clocks: One for HDMI (internal PLL), one for ADC (external from MISRC). 

It will sample the ADC with the ADC clock and output the HDMI signal with the HDMI clock. 

The ADC is data is written to a FIFO. During HDMI output it will read data from the FIFO, when the FIFO is empty it will not continue reading data until that line is finished. 

The last pixel of each line contains a 12 bit field of how many pixels contain data, the other 4-bit contains the frame counter (spread over all lines and a "magic" value to identify a hsdaoh stream).  

Essentially what the Tang Nano does is very simple, it doesn't know anything about the device that is receiving the HDMI data.

You could compare it to digital audio on videotapes stored (as video signal): [TC Video](https://www.youtube.com/watch?v=WVDCxTtn4OQ&t=1432s)


------------

The HDMI I2C Bus are the last two GPIOs with the Tang Nano adaptor PCB, basically all pins are used, but the most annoying one is probably the RGB led (also on GPIO). 

There is one pin on the header not used and the SD card slot has one pin that is not on the pin header and not used anywhere else, so 34 Bit is the maximum. 

If you de-solder the push buttons (and the debounce capacitors) you could get another 2 bit.

The normal LEDs are on ADC pins. As there is a buffer (like on the DdD) between the ADCs and the FPGA these LEDs are not a problem


# MISRC Boards


## Revision 2.0

- Mod: Add Extra DIP Switch for PCM 1802 modules
- Mod: BNC & SMA universal pads
- Mod: PCM1802 (duel chip)
- Mod: 4x RCA Audio Input.


## Revision 1.5 (First Release)

- Mod: BNC Connectors to DOSIN standard
- Fix: Cleanup Pads


## Revision 0.0.6 (1.0)

* Fix: Added capacitors at output from inverting charge pump to stabilize operation
* Mod: Changed zero adjust from center voltage control to inverting input offset to allow wider adjustment range (untested)
* Mod: Changed feedback resistor 1k3 to 1k to allow lower gains (useful for CVBS capture)
* Mod: Changed selectable impedances to 75, 50, 37.5 and 30 Ohms (useful for CVBS capture)
* Mod: Increased coupling capacitor values to 100µF and 470nF (useful for CVBS capture)
* Mod: Remove copper around screw holes to avoid possible ground connection when soldermask gets scratched
* New: Added selectable crystal oscillator as clock source
* New: Added input protection with transistor zener clamp (untested)


## Revision 0.0.5

* First hardware test build