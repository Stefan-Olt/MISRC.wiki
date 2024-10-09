# MISRC Capture


`misrc_capture` is a simple tool to trigger capture from the ADC channels and the AUX data pins.

This now has `misrc_extract` intergrated.


## Description


The MISRC captures with 2 ADC channels 12-bit and the 8-bit AUX data is interleaved into 32 bit words so you end up with a 32-bit word stream.


This tool interacts with hsdaoh takes the RF stream deinterleaves that data to s16 and or compresses it to FLAC.

The new and current capture workflow is using the Tang Nano as a FPGA and a UVC HDMI device, sending raw data over a YUV 4:2:2 stream.

You can save the RF stream in the following flavors

- 32-bit raw feed to file 
- 16-bit .s16 upacked data to file
- 16-bit .flac compressed data to file


# Usage


Create a folder which you wish to capture inside of, open it inside terminal and then run `misrc_capture`

Example RAW:

    misrc_capture -a video_rf.s16 -b hifi_rf.s16

Example with FLAC compression:
    
    misrc_capture -f -a video_rf.flac -b hifi_rf.flac 

You can also define its directory path of each RF stream manually: 

    misrc_capture -f -a /mnt/my_video_storrage/video_rf.flac -b ../../this/is/a/relative/path/hifi_rf.flac


- Run tools without arguments to see options

Usage:

`-d` device_index (default: 0)

`-n` number of samples to read (default: 0, infinite)

`-a` ADC A output file (use '-' to write on stdout)

`-b` ADC B output file (use '-' to write on stdout)

`-x` AUX output file (use '-' to write on stdout)

`-r` raw data output file (use '-' to write on stdout)

`-p` pad lower 4 bits of 16 bit output with 0 instead of upper 4

`-f` compress ADC output as FLAC
	
`-l` LEVEL set flac compression level (default: 1)

`-v` enable verification of flac encoder output


# Page End