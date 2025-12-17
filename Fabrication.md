# Fabrication 


The MISRC is a 2 sided, 2 layer PCB with a dedicated set of headers for a data interface sub-board (either FX3 USB 3.0 dev board or Tang Nano 20k Currently)

Thanks to assembly services today you can have almost any PCB fabricated!

`Total Cost: 250-330USD`(Relative to region & shipping)

> [!TIP]  
> You can also directly order pre-made MISRC V1.5a boards [here](https://ko-fi.com/s/a3abe4007e) which can be drastically cheeper for USA orders.

> [!TIP]  
>`Right-click --> open in new tab` to view full image files.


## Step 1


Firstly acquire the 3 pre-made products, that enable the MISRC to function. 

- [Tang Nano to FX3 Header Adaptor](https://ko-fi.com/s/617b72ab2c)
- [Tang Nano 20k](https://s.click.aliexpress.com/e/_DcwBOX3)
- MS2130 USB 3.0 - [Order Link 1](https://s.click.aliexpress.com/e/_DBaBiOp) / [Order Link 2](https://s.click.aliexpress.com/e/_okDl2Vf) 


## Step 2


Go to [PCBway Shared Project](https://www.pcbway.com/project/shareproject/MISRC_Multi_Input_Simultaneous_Raw_RF_Capture_Rev_1_0_998c1a4f.html)

Select `PCB+Assembly`

<img src="assets/images/Fabrication/PCBway-Order-Page-Start.PNG" width="300" height="">


## Step 3

> [!CAUTION]
> Configure options as listed below in the images/text. 

<img src="assets/images/Fabrication/PCBway-Fab-Assembly.PNG" width="600" height="">

- Turnkey
- Single Pieces
- Both Sides
- 1
- No
- Yes 

<img src="assets/images/Fabrication/PCBway-PCB-Fab.PNG" width="600" height="">

- Solder Mask - `Blue`
- Silkscreen  - `White`
- Surface finish - `HSL lead free` or `Immersion Gold ENIG` 
- Via Process - `Plugged with Solder Mask`
- Remove Product No - `Specify a location`


## Step 4


> [!CAUTION]
> Notice how "Components cost is 0.00 USD" this is due to parts always being quoted after the order is inspected for production. 

<img src="assets/images/Fabrication/PCBway-MISRC-Fab-Order-Basket.PNG" width="466" height="">

With any board order, you will have to manually confirm a few things via email after placing your order, the PCB is fabricated, parts cost is quoted then you can alter or proceed with population. 


## Step 5


You will most likely see a confirmation email about vias in the pads.

- The vias (overall) should just be covered/filled with soldermask (tented vias).
- The vias (in pads) should just be not filled or plugged via resin. (the cheapest option)

> [!NOTE]
> - The vias in the pads are there on purpose: 
> - There is a bottom pad on the voltage regulator, for hand soldering the vias are necessary to solder that pad, it's there for thermal reasons.


## Step 6


Flash your Tang Nano 20k, then add it to your MISRC PCB. 


## Hand Soldering 

> [!CAUTION]
> Hand soldering this board is not for beginners in soldering! If you haven't done any SMD soldering before with similar sized parts, it is recommended that you try an easier (and cheaper) project first! 

(Note add 1-2-3 step images)


As the board is built around `0603` standard size parts most people with a steady handy can hand solder these parts with a Bevel tip and a pair of tweezers.

Step 1: 

Clean your PCB with 99.9% IPA, this cleans any surface contaminate off.

Step 2:

Prepare your Flux, Solder & Components

Step 3:

You can use solder paste if you have a solder stencil made or manually populate each pad.

Or bare solder via coating the PCB with flux, with a clean and tinned tip populate 1 side of the pad then move the component with tweezers into the pad while melted via iron then simply flow a small amount of solder onto the other pad.

Step 4:

You will want to populate 2.54mm header pins last, and BNCs last as these are the hardest to de-solder and headers easiest to melt and very easy to damage pads without a de-soldering gun. 


# Page End