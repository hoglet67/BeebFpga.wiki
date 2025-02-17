# Introduction

This thread contains a few notes to help you get up and running with BeebFpga on the [Tang Nano 20K](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html).

BeebFpga for the Tang Nano 20K is still in development. The latest code can be found in github on the [dev-tang-debugger](https://github.com/hoglet67/BeebFpga/tree/dev-tang-debugger) branch.

There isn't yet an officicial release, so need to build it from source using the Gowin EDA IDA. This is covered next.

# Installing Gowin EDA

You need to download and install the latest version of the "Gowin EDA" IDE which is used for developing and programming the Gowin family of FPGAs. This can be found on the Gowin website.

In order to access the download page, you first need to register here:
https://www.gowinsemi.com/en/member/

(registration is quick)

Once registered, you should be able to login and download the latest version of Gowin EDA:
https://www.gowinsemi.com/en/support/download_eda

Gowin EDA supports the Windows, Linux and MacOS operating systems.

There are two different versions available:
* the Education Edition (V1.9.10.03 at the time of writing). This needs no license.
* the Full Edition (V1.9.11 at the time of writing). This needs (free) license that can take a couple of days to arrive.

Either version will build BeebFpga.

On Linux the download is a tar file (e.g. Gowin_V1.9.11_linux.tar.gz) and can be unpacked anywhere you like.

Here's a crib for Linux:
```
mkdir -p ~/gowin/v1.9.11
cd ~/gowin/v1.9.11
wget https://cdn.gowinsemi.com.cn/Gowin_V1.9.11_linux.tar.gz
tar xf Gowin_V1.9.11_linux.tar.gz
```
(this URL actually seems to bypass the requirement to register, but it's polite to do so anyway)

# Building BeebFpga

First, make sure you have git installed:
```
sudo apt-get install git
```
Then clone the BeebFpga github repository:
```
git clone -b dev-tang-debugger https://github.com/hoglet67/BeebFpga.git
```
Start Gowin EDA:
```
export PATH=~/gowin/v1.9.11/IDE/bin:$PATH
gw_ide
```
Select "Open Project" from the "Quick Start" panel and navigate to one of the two BeebFpga gowin projects:
* The "No Debugger" project is at  ```~/BeebFpga/src/gowin/tang20k/tang20k_nodebugger/tang20k.gprj```
* The "Debugger" project is at  ```~/BeebFpga/src/gowin/tang20k/tang20k_debugger/tang20k.gprj```

The only difference between the projects is the Debugger project includes the ICE-65C02 Debugger. This allows 6502 machine code to be debugged through a simple command-line serial interface (through the USB connection). The only disadvantage is this increases the build time.

Once the project is open:
- select the Process tab
- click on the green circular arrow icon in the tool bar to start a build
- building takes a few minutes, so go and make a cup of tea!
- a few WARNINGs are normal, but there should be no ERRORs

If the build is successful, then you can continue on to the programming step.

# Programming the Tang Nano 20K

There are actually three parts to this:
1. Programming the MS5351 Clock Generator (to configure 27MHz and 6.144MHz clocks)
2. Programming the ROM Image (into external FLASH)
3. Programming the FPGA Bitstream (into either FPGA SRAM or external FLASH)

## Programming the MS5351 Clock Generator

BeebFpga currently gets it's clock(s) from the external MS5351 clock generator:
- the CLK0 output should to be 27MHz; this is required.
- the CLK1 output should to be 6.144MHz; this is used for the on board I2S and the external S/PDIF digital audio.
- the CLK2 output is not currently used.

It's important that CLK0 and CLK1 are configured following the procedure below, otherwise you might get occasional glitches on the digital audio outputs (for the reasons explained below).

You'll need a serial terminal program for this step.

The expected baud rate is 115,200 baud. 

Connect up the Tang Nano 20K with the USB-C cable and start your terminal program.

On Linux the following command should work:
```
gtkterm -p /dev/ttyUSB1 -s 115200
```
In the Terminal type ^X ^C (Control-X Control-C) and you should see the TangNano20K> prompt.

Enter the following commands:
```
TangNano20K />pll P0:30,18,25 D0@P0:28,4,9 D1@P0:125,0,1 O0@D0 O1@D1
TangNano20K />pll_clk -s
```
So why are we not using the more well known pll_clk command?
```
TangNano20K />pll_clk O0=27M O1=6144K -s
```
This will appear to work, but the parameters used to generate the clocks are selected by the SiPEED BL616 firmware. The ratio between the two clocks is only approximate, and over time the clocks will drift.

In more detail, the ratio between the 27MHz and 6.144MHz should be exactly 1125/256 so clocks will remain phase locked.

The parameters that pll_clk chooses are:
* CLK0 (27MHz): 29,660213,1048575
* CLK1 (6.144MHz): 130,218453,1048575

The ratio here is (130 + 218453/1048575) / (29 + 660213/1048575) which works out to 1125.0000311552 / 256. That's an error of 27.6 parts per billion, which may not seem much. On a scope, one clock will be sliding past the other at 28ns per second. At this rate, a 48KHz audio sample (20.833us) will be dropped every 744 seconds (12 minutes). Or worse, the sample will be corrupted causing a audible click.

## Programming the Beeb ROM image

On startup, BeebFpga loads a set of standard ROMs from the external FLASH chip. So this needs to be programmed with an appropriate set of BBC ROMs. A standard set of ROMs (for both the ModelB and Master) are included in ~/BeebFpga/roms directory, together with a build script that concatenates them together. The result is a single 512KB file that contains (upto) sixteen 16KB ROMs for the ModelB and another sixteen for the Master. There's are plenty of slots free if you want to add ROMs of your own.

To build the ROM image run the following commands:
```
cd ~/BeebFpga/roms/
./make_rom_image_tangnano.sh
```
The output should look like:
```
-rw-rw-r-- 1 dmb dmb 524288 Feb 17 19:04 tmp/tang_image_combined_MMFS.bin
On a TANG Nano  9K program to external FLASH address 0x000000
On a TANG Nano 20K program to external FLASH address 0x500000
-rw-rw-r-- 1 dmb dmb 524288 Feb 17 19:04 tmp/tang_image_combined_MMFS2.bin
On a TANG Nano  9K program to external FLASH address 0x000000
On a TANG Nano 20K program to external FLASH address 0x500000
```
The images can be found in the ~/BeebFpga/roms/tmp directory.

Two different images have been built. There differ only in whether they include the MMFS or the MMFS2 file system. If you are unfamiliar with the BBC family of machines, it's probably best to go with MMFS for now.

The chosen image needs to be programmed to address 0x500000 in the serial FLASH chip on the Tang Nano 20K.

There are two ways to do this:
* Using the Programmer_cli command line tool
* Using the Programmer part of Gowin EDA

Connect the Tang Nano 20K to your machine with the provided USB-C cable.

At this point, nothing else needs to be connected, but you might as well also connect a HDMI cable.

### Using the Programmer_cli command line tool

TODO

### Using the Programmer part of Gowin EDA

In Gowin EDA, launch the Programmer from the Tools/Programmer menu (or by clicking on the Programmer icon in the toolbar, or selecting the Programmer from the Process tab).

You should immediately see Cable Setting dialog box. If the Gowin USB cable has been detected, click Save to acknowledge this. If not, then try the Query/Detect cable option. If this fails then you likely have driver problem. Consult the Gowin documentation for help.

Once the board is detected, you should see a "device" line that starts with GW2AR. Click on the device line to select it. Then

# Programming the FPGA Bitstream image

The FPGA bitstream can be programmed into either:
- FPGA SRAM, which is quick but non-persistant
- External FLASH, which is slower but survive power being cycles

It's recommended you start with the FPGA SRAM option, as this leaves the default Tang Nano 20K "Litex" program intack.

### Using the Programmer_cli command line tool

TODO

### Using the Programmer part of Gowin EDA

If you still have the programmer open (from programming the ROM image) then close it, and re-open to get the default device configuration.

You should immediately see Cable Setting dialog box. If the Gowin USB cable has been detected, click Save to acknowledge this. If not, then try the Query/Detect cable option. If this fails then you likely have driver problem. Consult the Gowin documentation for help.

Once the board is detected, you should see a "device" line that starts with GW2AR and is setup for the FPGA SRAM option.

Click on the device line to select it, then select Program.

# Testing BeebFpga

If the programming is successful, you should see the familiar BBC Computer 32K screen on the HDMI output.

TODO