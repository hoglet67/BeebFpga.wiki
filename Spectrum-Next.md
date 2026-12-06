## Contents

* [Latest Changes](#latest-changes)
* [Overview](#overview)
* [Known Issues](#known-issues)
* [Installation](#installation)
* [ROMs](#roms)
* [MMFS SD Card File System](#mmfs-sd-card-file-system)
* [Basic Operation](#basic-operation)
* [Membrane Keyboard Mapping](#membrane-keyboard-mapping)
* [PS/2 Keyboard Mapping](#ps2-keyboard-mapping)
* [Core Configuration](#core-configuration)
* [Co Processor Support](#co-processor-support)
* [ICE Debugger](#ice-debugger)
* [Examples](#examples)
* [Acknowledgements](#acknowledgements)

> [!NOTE]
> The above navigation links only seem to work if you have a github account and are logged in.

## Latest Changes

This page has been updated to reflect the Beta 10 release which is here:

https://github.com/hoglet67/BeebFpga/releases/latest

### Major new features:
* **Support for the new Issue 5 Spectrum Next model (KS3)** with the larger Xilinx Artix XC7A35T FPGA.
* **A new video pipeline** which results in more accurate core system timings in all video modes.
   * Simultaneous video output on the HDMI and DSub video ports in different formats is now possible.
   * The HDMI port is fixed at 720x576p50 (a format supported by all modern TVs).
   * The DSub port can be switched on the fly between RGB SCART (Config-3) and VGA (Config-4) formats.
   * The RGB SCART format is identical to that produced by an original BBC Micro (both interlaced and non-interlaced modes are possible)
   * The VGA format is fixed at 720x576p50, so requires a compatible monitor (e.g. a HP LP2065).
* **A new audio pipeline** giving a significant improvement in audio quality. This includes:
   * A mixer to normalize the levels of the various audio sources (SN76489 PSG, SID, Music 5000, Speech).
   * Volume controls (Config-1 = Volume Down; Config-2 = Volume Up).
   * A 3840-tap polyphase filter to resample the various audio sources to the 48KHz sample rate needed by HDMI.
* **Cassette input is now supported** (the Serial ULA and 6850 ACIA have been implemented).
* **The SN76489 PSG has been updated** to a more accurate implementation written by Matthew Hagerty ([link](https://github.com/dnotq/sn76489_audio)).
* **A TMS5220 Speech Processor has been added**. Note, at present the TMS6110 Speech ROMs are not implemented, so speech will only work with programs that write to the speech chip directly. As per the original machines, only the BBC Model B includes speech. For space reasons this feature is only available on the KS2 and KS3 cores.

### Minor new features:
* The Music 5000 synthesiser has been updated to the latest implementation which includes output filtering.
* The MMFS/MMFS2 file system ROMs have been updated to the latest versions (1.61).
* The Video NuLA support ROM is loaded by default (as ROM 2).
* The numeric keypad on an external PS/2 keyboard now works in the Master core.
* Right-ALT on PS/2 keyboard now acts as a alternative Config modifier (used with 0-9 keys).

### Bug fixes:
* Fixes several Video NuLA issues (logical palette mode, attribute modes, horizontal scrolling, left hand blanking).
* Fixes occasional "stuck key" with PS/2 keyboard input.
* Fixes occasional noise/jitter on Mode 7 screen (which would persist until the core was restarted).
* Fixes slight judder on VGA/HDMI when interlaced video modes used (e.g. Elite).
* Fixes several minor bugs in the 6522 implementation.
* Fixes minor bug in the SAA5050 implementation (relating to held mosaics).

Earlier releases of the BeebFpga cores can be found here:
* [Beta 9](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta9) (2024-06-21) [(wiki)](https://github.com/hoglet67/BeebFpga/wiki/Spectrum-Next/de6017ca6ee83cfb31c05d92ee7c2a1e431080f7)
* [Beta 8](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta8) (2023-07-26)
* [Beta 7](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta7) (2022-06-17)
* [Beta 6](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta6) (2022-06-08)
* [Beta 5](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta5) (2022-04-08)
* [Beta 4](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta4) (2020-09-21) [(wiki)](https://github.com/hoglet67/BeebFpga/wiki/Spectrum-Next/424d405827db499181ded73019a9cfbf5b185950)
* [Beta 3](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta3) (2020-04-24) [(wiki)](https://github.com/hoglet67/BeebFpga/wiki/Spectrum-Next/5b6836be5af7ce551731eaaca82d29b2051ccc7b)
* [Beta 2](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta2) (2020-03-19) [(wiki)](https://github.com/hoglet67/BeebFpga/wiki/Spectrum-Next/e63afb7071fd38a08009459d3bdc0f8e8bc005aa)
* [Beta 1](https://github.com/hoglet67/BeebFpga/releases/tag/specnext_beta1) (2020-03-09) [(wiki)](https://github.com/hoglet67/BeebFpga/wiki/Spectrum-Next/54e35545a9a27c74312771d648ce0731867ddf30)

## Overview

[[images/R0000329.jpg]]

The Beeb Fpga project now includes four cores for the Spectrum Next:
* a BBC Model B core configured to use the MMFS filesystem
* a BBC Model B core configured to use the MMFS2 filesystem
* a BBC Master core configured to use the MMFS filesystem
* a BBC Master core configured to use the MMFS2 filesystem

These cores include a common set of features:
* High quality HDMI (720x576p50) and DVI (720x540p50) output 
* High quality VGA output (720x576p50)
* Original RGB SCART output (720x576i50 and 720x288p50)
* Membrane and PS/2 Keyboard support
* Dual Joystick support (switched, not gamepads)
* Mouse support
* Beeb SID support
* Music 5000 support
* Internal 4MHz 65C02 Co Processor (e.g. for Tube Elite!)
* External PiTubeDirect Co Processor, see [Co Processor Support](#co-processor-support) below
* VideoNuLA (an extended colour palette and additional attribute based screen modes)
* MMFS/MMFS2 SD Card File System via a high speed SPI interface
* Integrated ICE 6502/65C02 debugger (uses the Joystick 2 connector as a 115,200 baud serial port)
* Cassette input support 

## Known Issues

* There is an issue that can cause the Spec Next Core Chooser to get confused between the MMFS and MMFS2 versions of the cores, if both are present on the SD card. The symptoms include being unable to launch the MMFS2 version of the core, launching the wrong version, or being prompted that an update is available when you have already installed the latest versions. This will be fixed in the Beta 11 release expected within the next couple of weeks. In the mean time, as a work around, it's recommended you choose to which version to use (MMFS or MMFS2) and delete the cores for the other version from the SD card. For more information, see [this thread on stardot](https://stardot.org.uk/forums/viewtopic.php?p=499231#p499231).

* The Spec Next keyboard mapping is not ideal for many BBC games due to the different number of keys. An external PS/2 keyboard makes the core much easier to use.

## Installation

> [!IMPORTANT]
> The Beta 4 and later releases require version v1.29e or later of TBBLUE.FW (“the next firmware”) and version 3.01.08 or later of TBBLUE.TBU ("the next core").

The best way to use the BeebFpga cores is to create a dedicated SD card for use in the external SD card slot.

1. Start with a new/blank SD card (2GB - 32GB capacity, formatted with FAT32 file system).

2. Copy a BEEB.MMB file onto the blank card.

This is an archive of disk images that the MMFS file system will access. If you already have one of these you can use it. Otherwise, unzip the one here:
https://github.com/hoglet67/BeebFpga/releases/download/specnext_beta10/BEEB.MMB.zip

> [!IMPORTANT]
> MMFS needs the BEEB.MMB file to be contiguous on the SD card. You must copy this file first to ensure the it is not fragmented. 

3. Download the latest Complete System/Next distribution from here:
https://www.specnext.com/latestdistro

Unzip this to the root of the SD card.

Here's a direct link to v26.11a which is the latest version (as of 2nd December 2026):
https://downloads.specnext.com/distro/26.11a/sn-complete-26.11a.zip

4. Download the latest BeebFpga cores from here:
https://github.com/hoglet67/BeebFpga/releases/latest

The BeebFpga cores are packaged in a single zip file named:
- beeb_fpga_spec_next_YYYYMMDD_HHMM.zip

Unzip the file onto the root of the SD card.

This contains four cores:
* a BBC Model B core configured to use the MMFS filesystem
* a BBC Model B core configured to use the MMFS2 filesystem
* a BBC Master core configured to use the MMFS filesystem
* a BBC Master core configured to use the MMFS2 filesystem

MMFS is a SD card file system that provides access to thousands of disk images within a single container file (aka a BEEB.MMB file).

MMFS2 is an alternative file system that is still in development that dispenses with the MMB container file and allows individual .ssd and/or .dsd disk images to be directly used.

> [!IMPORTANT]
* There is an issue that can cause the Spec Next Core Chooser to get confused between the MMFS and MMFS2 versions of the cores if both are present on the SD card. The symptoms include being unable to launch the MMFS2 version of the core, launching the wrong version, or being prompted that an update is available when you have already installed the latest versions. This will be fixed in the Beta 11 release expected within the next couple of weeks. In the mean time, as a work around, it's recommended you choose to which version to use (MMFS or MMFS2) and delete the cores for the other version from the SD card. For more information, see [this thread on stardot](https://stardot.org.uk/forums/viewtopic.php?p=499231#p499231).

The rest of this wiki page assumes MMFS is being used.

5. Insert the SD Card into the external SD slot of the Spectrum Next.

When you start the Spectrum Next, press "C" to launch the Core Chooser menu and follow the on-screen instructions. If you have installed the everything correctly, you should find "Acorn BBC Master MMFS" and "Acorn Model B MMFS" cores are now available. Follow the on-screen instructions to program these into FLASH. You may use any slot.

> [!IMPORTANT]
> On systems that have two SD Card slots, the BBC MMFS file system will always look for the BEEB.MMB file on the external SD Card. Even if the BBC Cores are installed on the internal SD card (not recommended), an external SD card is needed for the BEEB.MMB file. The same is true of the MMFS2 versions. 

## ROMs

The BBC Micro (Model B) core includes the following ROMs:
* OS 1.20  (OS ROM)
* Basic 2 (ROM 15)
* RAM Master (ROM 14; a Sideways ROM manager utility)
* MMFS 1.61 (ROM 8; a SD Card File System)
* Video NuLA support ROM v1.02 (ROM 2)

The BBC Master core includes the following ROMs:
* MOS 3.20  (OS ROM)
* Terminal (ROM 15)
* View (ROM 14)
* ADFS (ROM 13)
* Basic 4 (ROM 12)
* Edit (ROM 11)
* View Sheet (ROM 10)
* MMFS 1.61 (ROM 9; a SD Card File System)
* DFS (ROM 8)
* Owl Logo (ROM 3)
* Video NuLA support ROM v1.02 (ROM 2)

The ROMs are pre-loaded by the Spec Next core loader. Control is then passed to the Beeb Fpga core, which validates each of the ROMs by doing a CRC check before starting the core. This only takes a few seconds and is useful because of ROM corruption issues (that are hopefully now resolved). To speed up the boot process, this CRC check can be disabled in the beeb.cfg file.

## MMFS SD Card File System

MMFS is a modern SD Card File System widely used in the Acorn community, and is included as standard in the Beeb FPGA Cores. MMFS uses a FAT32 formatted SD Card containing a single file called BEEB.MMB. This file is normally ~100MB and is a concatenation of 511 raw 200KB 80-track disc images.

There is one key limitation with MMFS's use of the SD Card:
- BEEB.MMB must occupy contiguous sectors on the SD Card (i.e. it cannot be fragmented)

For this reason, the BEEB.MMB file must be the first file copied onto a blank SD card.

Here is a link to a standard BEEB.MMB file:
https://github.com/hoglet67/BeebFpga/releases/download/specnext_beta10/BEEB.MMB.zip

It contains the following
- Disk 0: Stairway to Hell Archive MENU
- Disk 1: Blank (formatted)
- Disk 2: Blank (formatted)
- Disk 3: Klaus Dormann 6502 Test Suite
- Disk 4: Bruce Clark BCD Test Suite
- Disks 20-252: Stairway to Hell Archive Disks
- Disk 299: 6502 Co Processor Life
- Disks 301-315: Beeb SID Demos
- Disk 320: Music 5000 System Disk
- Disks 323-352: Music 5000 Compilation Disks
- Disk 360: Bad Apple
- Disk 370: Video NulA System Disk
- Disks 371-377: Video NulA Demo Disks (gallery, games, etc)
- Disks 381-396: TrickySoft games ([link]())
- Disks 401-428: BitShifters games/demos ([link](https://bitshifters.github.io/))
- Disks 431-439: Some recent games/demo development snapshots

See the examples section below for some things to actually try out!

The complete MMFS Command Reference can be found here:
https://github.com/hoglet67/MMFS/wiki/Command-Reference

## Basic Operation

There are several user configurable options that affect the operation of the BeebFpga core. These affect the video format, audio format, coprocessor selection and debugger. The power-up default values of these options are set in the core's beeb.cfg file. They can also be changed on-the-fly using a set of ten virtual config keys (referred to as Config-0 through to Config-9).

On the Membrane keyboard, the yellow button in conjunction with a number key (0-9) selects a particular config key. For example, Config-1 is bound to Yellow + 1.

On the PS/2 keyboard, the right Alt key with a function key (F1..F10) selects a particular config key. For example, Config-1 is bound to RightAlt-F1. As there is no F0, Config-0 is bound to RightAlt-F10.

These configuration options are not persistent. So each time the core is re-loaded, they will be set from the beeb.cfg. See [Core Configuration](#core-configuration) for what can be configured in each core.

### Volume:

The HDMI and Audio Out volume level can be controlled with:
* Config-1 - Volume down by ~3dB
* Config-2 - Volume up by ~3dB

The range between min and max is about 20 steps.

### Video Output Mode:

The HDMI video port is fixed at 720x576p50

The DSub video can be switched between RGB SCART and VGA:
* Config-3 - RGB SCART (720x576i50)
* Config-4 - VGA (720x576p50)

The RGB SCART mode is identical to an original BBC Micro. It requires a VGA to SCART cable and a television with an RGB capable SCART input. This mode will result in a blank screen on most VGA monitors.

The VGA mode is 50Hz, so your TV/Monitor must support 50Hz for this to work.

(For VGA I personally use a HP LP2065 monitor, which is excellent. Depending on the monitor, you may need to play around with the monitor's CLOCK and PHASE settings to get a good looking image.)

### Additional HDMI options:

In addition to the main video mode, certain aspects of the HDMI stream can be adjusted:

* Config-5 - Toggle between HDMI (with audio + metadata) and DVI modes
* Config-6 - HDMI aspect: auto (default)
* Config-7 - HDMI aspect: 4:3
* Config-8 - HDMI aspect: 16:9

Whilst older DVI monitors are electrically compatible with HDMI, the presence of HDMI audio and metadata can prevent the video signal from being accepted. Config-5 turns off HDMI all audio and metadata, improving compatibility. The signal format is then effectively DVI.

In HDMI mode the signaled aspect ratio can be adjusted by the user. The default behaviour (Config-6) is to select a 4:3 aspect ratio in Mode 0-6 and a 16:9 aspect ratio in Mode 7. This is done to avoid Mode 7 looking overly narrow, as it's only 480 pixels wide, compared to 640 in Mode 0-6.

Alternatively, you can select Config-7 for a fixed 4:3 aspect ratio, or Config-8 for a 16:9 aspect ratio.

It's important to note that changing the aspect ratio doesn't actually change the video content of the image in any way. It's just signalling to the TV how the source wants the "program" to be displayed.  Most TVs allow the "program" aspect ratio to be overridden (i.e. ignored), so do check that the Aspect Ratio on TV is also set to "auto" or "original".

### Miscellaneous options:

There are two further configuration options:

* Config-9 - On the Model B this cycles between the available Co Processor Modes: Off, Internal, External if available. The default is off. A Control-BREAK is needed after changing this setting. This is a Model B only setting, because the Master uses the build it *CONFIG. TUBE/NOTUBE/INTUBE/EXTUBE settings for Co Processor selection.

* Config-0 - Debug on/off. The default is off. This setting enables the ICE-6502/65C02 debugger; see [ICE Debugger](#ice-debugger) for more details.

### Green Button

The green button on the Spec Next is no longer used.

### Red Button

A short press on the Red (Reset) button will perform a power-up reset of the Beeb Core. This should recover from any possible program crash and restore all the default settings.

A long (1s) press on the Red (Reset) button will reconfigure the system back to the Spec Next core. This saves having to power cycle.

## Membrane Keyboard Mapping

Mapping the 58-key Spectrum Next keyboard to 74-key BBC Micro keyboard was somewhat of a challenge.

The mapping is as follows:

| Spec Next Key | Beeb Key |
|---------------|----------|
| BREAK | BREAK |
| EDIT | ESCAPE |
| TRUE VIDEO | TAB |
| INV VIDEO | COPY |
| CAPS LOCK | CAPS LOCK |
| GRAPH | CTRL |
| CAPS SHIFT | SHIFT |
| EXTEND | See below |
| SYMBOL SHIFT | See below |
| DELETE | DELETE |
| ENTER | RETURN |
| Up/Down/Left/Right | Up/Down/Left/Right |
| A-Z | A-Z |
| 0-9 | 0-9 |
| ; | ; and + |
| " | : and * |
| , | , and < |
| . | . and > |

This misses out the following Beeb keys:
- @
- &#8208; and =
- ^ and ~
- / and |
- [ and {
- ] and }
- _ and £
- / and ?

To access these, it's necessary to use the Spec Next SYMBOL SHIFT as a modifier, which operates exactly as it does in the Spec Next core. For example, SYMBOL SHIFT + L should give you =. i.e. just look for the key cap with the symbol character you need.

The EXTEND key is also used as a modifier to access the 10 red BBC function keys. For example, F1 is Extend + 1.

Finally, on the Membrane keyboard, the yellow button in conjunction with a number key (0-9) selects a particular config key. For example, Config-1 is bound to Yellow + 1.

See [Basic Operation](#basic-operation) for a description of the config keys.

## PS/2 Keyboard Mapping

The PS/2 Keyboard mapping is the same as other Beeb Fpga implementations (and most BBC Emulators), and attempts to map keys by physical position. 

For example, the Beeb ; key is next to L, and the Beeb : key is just to the right of that, just like they are on a real Beeb keyboard.

This can be confusing at first, but it gives a better experience when playing games (most of the time!)

On the PS/2 keyboard, Right-Alt with a function key (F1..F10) selects a particular config key. For example, Config-1 is bound to Right-Alt-F1. As there is no F0, Config-0 is bound to Right-Alt-F10.

See [Basic Operation](#basic-operation) for a description of the config keys.

Other notable Beeb keys are:

| PS/2 Key | Beeb Key |
|---------------|----------|
| F12 | BREAK |
| Esc | ESCAPE |
| End | COPY |
| Backspace | DELETE |

## Core Configuration

This Beeb cores are integrated with the standard Spec Next configuration files, which are used to determine the default video mode and keyboard type.

In addition, there is now a Beeb-specific configuration file (beeb.cfg) in each of the core directories.

### General settings

These apply to both the BBC Master and BBC Micro (Model B) cores:
```
; =====================================
; General settings
; =====================================

; DSub Video Format                                                                                                                                                   
;     0 = RGB SCART (720x576i50)                                                                                                                                      
;     1 = VGA (720x576p50)                                                                                                                                            
;                                                                                                                                                                     
; default is inherited from config.ini (the scandoubler setting)                                                                                                           
                                                                                                                                                                      
; video = 1   

; HDMI Audio
;     0=off
;     1=on
;
; default is inherited from config.ini

; hdmi_audio = 1

; HDMI Aspect Ratio
;     0=auto
;     1=4:3
;     2=16:9

hdmi_aspect = 0

; ICE Debugger (via UART on Joystick2)
;     0=off
;     1=on

debug = 0

; PS/2 Mode
;    0=keyboard
;    1=mouse
;
; default is from from config.ini

; ps2_mode = 0

; Default mixer volume                                                                                                                                                
;     00-14 (hex)                                                                                                                                                     
                                                                                                                                                                      
volume = 10 

; Show BeebFPGA Splash Screen
;     0=off
;    >0=on (value = duration in 100ms units)

splash = 14 ; hex!

; Whether to check the ROM crcs
;     0=no
;     1=yes
;

romcheck = 1
```
### BBC Master settings
```
; =====================================
; BBC Master specific settings
; =====================================

; CMOS RAM Settings
; See http://beebwiki.mdfs.net/CMOS_configuration_RAM_allocation

; cmos0f bit 0 is 0:NOTUBE 1:TUBE
; cmos10 bit 2 is 0:INTUBE 1:EXTUBE

cmos05 = C9 ; Default Filing System / Language
cmos06 = FF ; ROM frugal bits (*INSERT/*UNPLUG)
cmos07 = FF ; ROM frugal bits (*INSERT/*UNPLUG)
cmos08 = 00 ; Edit startup settings
cmos09 = 00 ; reserved for telecommunications applications
cmos0A = F7 ; VDU mode and *TV settings
cmos0B = 63 ; ADFS startup options, keyboard settings, floppy params
cmos0C = 20 ; Keyboard auto-repeat delay
cmos0D = 08 ; Keyboard auto-repeat rate
cmos0E = 0A ; Printer ignore character
cmos0F = 2C ; Default printer type, serial baud rate, ignore status and TUBE select
cmos10 = 84 ; Default serial data format, auto boot option, int/ext TUBE, bell amplitude

; ROM CRCs, for checking during boot

crc00 = 0000
crc01 = 0000
crc02 = bf0c
crc03 = 81db
crc04 = 9402
crc06 = 0000
crc07 = f2f3
crc08 = c433
crc09 = 9fe0
crc0A = e7c4
crc0B = b5b6
crc0C = 61d7
crc0D = b279
crc0E = 7621
crc0F = 64af
```

### BBC Micro (Model B) settings
```
; =====================================
; BBC Model B specific settings
; =====================================

; Co Processor selection
;     0=disabled
;     1=internal
;     2=external

copro = 0

; Keyboard DIP settings
; See p246 of Advanced User Guide

keydip = 00

; ROM CRCs, for checking during boot

crc00 = 0000
crc01 = 0000
crc02 = bf0c
crc03 = 0000
crc04 = 5cbf
crc06 = 0000
crc07 = f2f3
crc08 = 03c1
crc09 = 0000
crc0A = 0000
crc0B = 0000
crc0C = 0000
crc0D = 0000
crc0E = 36b8
crc0F = 4274
```

## Co Processor Support

BeebFpga provides:
* an internal 4MHz 65C02 Co Processor (good for Tube Elite!)
* an external Pi Co Processor (using the Raspberry Pi Accelerator with the PiTubeDirect firmware)

The Internal Co Processor is always available, as it's included in the FPGA itself.

The External Co Processor requires a Pi Accelerator to be present, and this needs to be running the PiTubeDirect firmware. Specifically, the [hognose-fixes](https://github.com/hoglet67/PiTubeDirect/releases/tag/hognose-fixes) or [indigo-alpha](https://github.com/hoglet67/PiTubeDirect/releases) releases of PiTubeDirect must be used. This release should be unzipped onto a blank FAT32 formatted SD card.

PiTubeDirect also provides a second display, using the mini-HDMI port on the Raspberry Pi. More details on using this are provided below.

### Co Processor selection on the Master Core

On the Master core the Co Processor is selected using the build-in *CONFIGURE command:

To enable Co Processor support:
```
*CONFIGURE TUBE
```
To disable Co Processor support:
```
*CONFIGURE NOTUBE
```
To give the internal Co Processor priority use:
```
*CONFIGURE INTUBE
```
To give the external Co Processor priority use:
```
*CONFIGURE EXTUBE
```
After changing these settings, Ctrl-BREAK must be used (Ctrl is mapped to the Graph key on the membrane keyboard).

The *STATUS command will display the current configuration.

The defaults are:
```
*CONFIGURE NOTUBE
*CONFIGURE EXTUBE
```
These defaults can by modified by editing the Master core beeb.cfg file and changing the cmos0f/cmos10 settings:
```
; cmos0f bit 0 is 0:NOTUBE 1:TUBE

; Default to *CONFIGURE NOTUBE
cmos0F = 2C
; Default to *CONFIGURE TUBE
cmos0F = 2D

; cmos10 bit 2 is 0:INTUBE 1:EXTUBE

; Default to *CONFIGURE INTUBE
cmos10 = 80
; Default to *CONFIGURE EXTUBE
cmos10 = 84
```
### Co Processor Configuration on the Model B Core

On the Model B there is no built in command for Co Processor selection. Instead, the Config-9 button can be used to cycle between the available options:
* Off
* Internal
* External (if available)

The default is Off.

This default can by modified by editing the Model B core beeb.cfg file and changing the copro setting:
```
; Co Processor selection
;     0=disabled
;     1=internal
;     2=external
copro = 0
```
### External Co Processor detection

When the FPGA core boots, it passively detects the presence of the external Co Processor by looking for a specific value (0x55) on the data bus between the FPGA and the Pi. The PiTubeDirect firmware outputs this value when not selected using weak pullups. Only if this value is detected is the external Co Processor bus interface enabled. This prevents the possibility of bus conflicts between FPGA and the Pi if other firmware (e.g. NextPi or AlpineNext) is installed.

The BeebFpga boot screen will indicate whether the external Co Processor has been detected, for example:
* External PiTube detected (0x55)
* External PiTube not detected (0xXX)

Important: You must be running the [hognose-fixes](https://github.com/hoglet67/PiTubeDirect/releases/tag/hognose-fixes) or [indigo-beta1](https://github.com/hoglet67/PiTubeDirect/releases/tag/indigo-beta1) release of PiTubeDirect for this detection to work.

### External Co Processor usage

The PiTubeDirect firmware implements many different BBC Micro Co Processors.

It will default to Co Pro number 24, which is a very fast 65C02 that uses "JIT" technology to run at an equivalent speed of about 500MHz.

To select another Co Processor use:
```
*FX 151,230,n
```
then press Ctrl-BREAK.

The following values of n are supported:
```
 n   Processor
 0   65C02 (fast)
 1   65C02 (3MHz, for games compatbility)
 2   65C102 (fast)
 3   65C102 (4MHz, for games compatbility)
 4   Z80 (1.21)
 5   Z80 (2.00)
 6   Z80 (2.2c)
 7   Z80 (2.30)
 8   80186
 9   MC6809
11   PDP-11
12   ARM2
13   32016
14   Disabled
15   ARM Native
16   LIB65C02 64K
17   LIB65C02 256K Turbo
18   65C816 (Dossy)
19   65C816 (ReCo)
20   OPC5LS
21   OPC6
22   OPC7
23   RISC-V
24 * 65C02 (JIT)
28   Ferranti F100-L
```
Note: The new RISC-V Co Pro was added in the indigo versions of PiTubeDirect.

### External Co Processor Test Programs

The External 65C02 Co Processor(s) include some built-in test programs that are copied into memory when the Co Processor is first selected.

1. SPHERE Test

This is a simple graphical test.
```
OLD
LIST
RUN
```
LIST will show the PiTubeDirect firmware version.

2. TRIANGLE Test

This is another simple graphical test.
```
PAGE=&C00
OLD
RUN
```
3. CLOCKSP

This is a standard BBC benchmark.
```
PAGE=&1000
OLD
RUN
````
4. Co Processor List

This will list the available Co Processors.
```
CALL &2000
```
5. 6502 DORMANN Tests

This is a 6502 test suite written by Klaus Dormann.
```
CALL&3400
```
6. 65C02 DORMANN Tests

This is a 65C02 test suite written by Klaus Dormann.
```
CALL&C000
```
### Using the PI HDMI Port as a second display

PiTubeDirect also includes a VDU driver allowing HDMI output from the Pi with many screen modes. See [Pi-VDU-Driver](https://github.com/hoglet67/PiTubeDirect/wiki/Pi-VDU-Driver) and [Pi-VDU-Fonts](https://github.com/hoglet67/PiTubeDirect/wiki/Pi-VDU-Fonts) for more details.

To enable this, edit the cmdline.txt file on the Pi SD Card and set vdu=1

## ICE Debugger

The BBC Cores now include a powerful ICE ("In-Circuit-Emulator) debugger, to allow machine code programs running on the core to be debugger.

The debugger uses joystick port 2 as a 115,200 baud serial port.

The following connections are used:
- Pin 7 - Serial Out from ICE Debugger
- Pin 8 - GND
- Pin 9 - Serial In to ICE Debugger

You must use a 3.3V levels Serial Cable, such as one designed to work with a Raspberry Pi.

The only software required is a basic terminal emulator on a PC/Laptop.

To enable the debugger, edit beeb.cfg and set debug=1, then restart the core.

In the terminal emulator, when the core boots you should see a banner like:
```
ICE-65C02 In-Circuit Emulator version 0.981
Compiled at 16:19:10 on Dec 15 2019
8 watches/breakpoints implemented
Tracing every 1 instructions while single stepping
CPU free running...
```
Hitting return in the terminal emulator should get you a command prompt:
```
>>
```
You can then type help:
```
>> help
```
Further documentation can be found here:
https://github.com/hoglet67/AtomBusMon/wiki

In particular, there is a command reference here:
https://github.com/hoglet67/AtomBusMon/wiki/User-Manual---Command-Reference

## Examples

Unless otherwise stated, these examples assume the Master version of the Core is loaded, and the membrane keyboard is being used.

### Planetoids
```
CapsShift-BREAK to boot STH Menu
43
E
Enter
```
CapsShift on the Membrane Keyboard maps to the Shift key on the BBC.

### Rocket Raid
```
CapsShift-BREAK to boot STH Menu
47
T
Enter
```
### List all TrickySoft Games
```
*DCAT 380 399
```
### Play TrickySoft AstroBlaster
```
*DBOOT 382
```
or
```
*DBOOT ASTROBLASTER
```
If you switch to the BBC Micro version of the core, then AstroBlaster uses the TMS5220 speech chip for speech.

### Play TrickySoft Phoenix
```
*DBOOT 390
```
or
```
*DBOOT PHOENIX
```

### Tube Elite
```
Enable the Co Processor by pressing Config-9 (Yellow + 9)
Graph-Break
*DIN 45
*TUBEELT
Space
Extend-0 to launch
```
Graph on the membrane keyboard maps to the Control key on the BBC.

Extend on the membrane keyboard is used as a "modifier" to access the BBC function keys.

The flight controls are documented here:
http://www.elitehomepage.org/playguide.htm#A14

And here's a scan of the original "Space Trader's Flight Training Manual":
https://openretro.org/file/37a540d376344ac9add72431ecf70ab46dfb7fe4

The Spec Next keyboard layout is not ideal for this!

### List the BitShifters Games/Demos
```
*DCAT 400 429
```
Most of these need the BBC Master core.

### Run BitShifters 2020 Nova Demo (Evil Influences)
```
*DBOOT 420
```

### Music 5000
```
*DBOOT 320
Wait for the machine to reboot
*DBOOT 320
Use Up/Down/Enter to select "Load program"
Enter filename: ppach
Enter to "Run program"
```

Other music files on this disc are:
- concert
- pavane
- ppach
- jukebox

After pressing Escape, F0 (Extend-0) will return to the menu.

### Beeb SID
```
*DBOOT 305
```
( or any disk from 301 to 315)

### SN76489 Sampled Sounds (latest techniques)

```
*DBOOT 436     (Lost Patrol)
*DBOOT 437     (Batman the Caped Crusader)
*DBOOT 438     (Supercars)
*DBOOT 439     (Castle Master)
```
For further details, see [this thread](https://stardot.org.uk/forums/viewtopic.php?t=34013).

### Video NuLA Gallery 1/2

Volume 1:
```
*DBOOT 371
```
Volume 2:
```
*DBOOT 372
```
To reset the colours after using these:
```
*VNRESET
```
## Acknowledgements

BeebFpga is based on earlier work (2011) by Mike Stirling on a BBC Micro FPGA Core for the Altera DE1. That work can be found [here](https://github.com/mikestir/fpga-bbc)

Many thanks to the Phoebus Dokos, Simon Goodwin, and the Spectrum Next team for their support over the years with hardware donations, without which porting the cores to the Spectrum Next would not have been possible.

Many thanks also to DominicBeesley, BigEd, and the rest of the folk on stardot for their help and support over the 10+ years that BeebFpga has been under development.

The latest BeebFpga cores include core.nxi image files for Model B and Master machines used by the new Spectrum Next Core Chooser. These were created by Gavin Horricks and published via the Spectrum Next facebook group. Many thanks to Gavin for making these freely available to the community, and giving permission to include them with the BBC cores.
