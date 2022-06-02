## Overview

The BeebFpga project includes four cores for the Papilio Duo:
* a BBC Micro (Model B) core with the original Video ULA
* a BBC Master core with the original Video ULA
* a BBC Micro (Model B) core with VideoNuLA
* a BBC Master core with VideoNuLA

These cores are designed to work with:
* the [Papilio Duo](http://papilio.cc/index.php?n=Papilio.PapilioDUOHardwareGuide) (either the 512KB or the 2MB model)
* the [Classic Computing Shield](http://papilio.cc/index.php?n=Papilio.ClassicComputingShield)

These boards can still (as of 2022) be bought from Seeed Studio:
* https://www.seeedstudio.com/Papilio-DUO-512KB-p-2328.html
* https://www.seeedstudio.com/Classic-Computing-Shield-V1-01.html

The BBC Micro cores use a T65 6502 implementation. The BBC Maaster cores use Alan Daly's 65C02 implementation. Both of these are 100% cycle accurate.

These cores include a common set of features:
* Original sRGB output @ 50Hz
* High quality VGA output @ 50Hz
* High quality HDMI/DVI output via an external 12-bit RGBtoHDMI)
* VideoNuLA (an extended colour palette, and additional screen modes)
* Internal 4MHz 65C02 Co Processor (for Tube Elite!)
* PS/2 Keyboard
* Single Joystick
* Music 5000
* MMFS SD Card File System (using a seperate SPI port &FEAx for maximum compatibility)
* Integrated ICE 6502/65C02 debugger (uses USB Serial Port at 115,200 baud)

There are a number of additional features present in the code base that are disabled due to space and/or I/O limitiations:
* Dual Joystick
* AMX Mouse
* Beeb SID
* Extenal PiTubeDirect Co Processor
* Second Joystick

## Jumper Options

The block of jumpers on the Classic Computing Shield are:
* Jumper 1: Video Mode (Off = RGBS, On = VGA)
* Jumper 2: 6502 Co Processor (Off = Disabled, On = Enabled)
* Jumper 3: Model (Off = Model B, On = Master 128)
* Jumper 4: Video ULA Type (Off = Original ULA, On = VideoNuLA)

## Video Connections

There are three ways to get video out of BeebFpga:

### sRGB Video

(Jumper 1 should be off)

In this mode BeebFPGA outputs an Analog sRGB video signal with identical characteristics to the original BBC Micro.

The video is output on the VGA connector, using the following pins:
- Pin 1: Red (0.7v)
- Pin 2: Green (0.7v)
- Pin 3: Blue (0.7v)
- Pin 13: Composite Sync (3.3V TTL)
- Pin 14: 3.3V
- Pins 6, 7, 8, 10, 11: Ground

To connect to a old-school Analog RGB Monitor (with a 6-pin DIN connector), a custom cable will need to be made.

To connect to a more modern SCART-compatible TV, then a Spectrum Next Analog RGB cable can be used.

This mode provides maximum compatibility with pretty much all existing software.

Note: Many TVs with SCART support both RGB and Composite, with selection being automatic based on the voltage on pin 16. If the voltage is 3V or above, then the TV should select the RGB input mode. This voltage can be sources from Pin 14 on the VGA connector, which outputs a fixed 3.3V (via a 82.5R resistor).
 
### VGA Video

(Jumper 1 should be on)

In this mode BeebFPGA outputs an 50Hz (Vertical) / 31.250HKz (Horizontal) VGA video signal, using a scan doubler.

An ordinary VGA cable can be used.

Note: Not that many VGA Monitors support 50Hz Vertical timing, so check the specifications.

A HP LP2065 works very well (and is 4:3 aspect ratio)

This mode provides very good compatibility with existing software, but there are one or two known test cases that don't work.

### HDMI Video

(Jumper 1 should be off)

This mode provides maximum compatibility with pretty much all existing software.

The Classic Computing Shield needs to be split and the wing on the left hand side detached. This allows a cable for the 12-bit digital RGB video to be connected to RGBtoHDMI, via the RGBto HDMI 12-bit extender.

A custom cable is will need to be made up.

Here is a photo of mine (designed for the v1 12-bit extender; v2 is slightly different):

## Keyboard

Connect a PS/2 Keyboard to PS2/A connector

It's also possible to use a USB keyboard (via a purple PS/2 to USB adapter), but only if the keyboard support PS/2 mode (which is never clearly documented, so you just needs to try it).

## Programming

