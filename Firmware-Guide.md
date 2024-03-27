# Firmware


The MISRC uses an basic or dumb design, with a full hardware control configuration, i.e firmware/software just takes a 32-bit raw stream of digital data that the FX3 USB 3.0 board neatly bundles into a single interleaved stream and dumps it to file on a host system or PC, so the scope of complexity is very small as we are not doing much more then accepting the data and saving it to disk.


## Downloads


[Mirror 1](https://mega.nz/file/tp0RmDQL#gToGoT7L_YZND5TDu17gc_khjwEW0pG5Lkm6OTKmCDY) / [Mirror 2](https://pastebin.com/Pd33s95N)


# Manually Building


MISRC uses a (modified) firmware for the FX3 provided by Infineon (Cypress) in the [Infineon Developer Community](https://community.infineon.com/t5/USB-superspeed-peripherals/EZ-USB-FX3-Explorer-kit-as-16-channel-logic-analyzers-gt-dropped-samples-after/m-p/635325/) 

Download and install the [EZ-USB FX3 SDK](https://www.infineon.com/cms/de/design-support/tools/sdk/usb-controllers-sdk/ez-usb-fx3-software-development-kit/)

Modifications:

- Change bus width in GPIF II Designer to 32 bit instead of 16 bit
- Change the top value of the counter variable from 8191 to 4095 in the state machine diagram
- Select external clock source (only for building a firmware to use external clock/oscillator)


