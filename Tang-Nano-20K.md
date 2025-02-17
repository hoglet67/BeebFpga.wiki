# Introduction

This thread contains a few notes to help you get up and running with BeebFPGA on the Tang Nano 20K

# Latest version

BeebFPGA for the Tang Nano 20K is still in development. The latest code can be found on the [dev-tang-debugger](https://github.com/hoglet67/BeebFpga/tree/dev-tang-debugger) branch.

There isn't yet an officicial release, so you will need to build it from source using the Gowin IDE.

# Install the Gowin EDA IDA

These instructions are for Linux, and will need to be adapted for other operating systems.

Install the latest version of the Gowin EDA IDE.

You will need to register with Gowin to be able to download this from the website:
https://www.gowinsemi.com/en/member/
(this happens immediately)

Once logged in, you should be able to download the latest version for your OS here:
https://www.gowinsemi.com/en/support/download_eda

Download the latest Education Edition (V1.9.11 at the time of writing). This needs no license and is sufficient to build BeebFPGA. Alternatvely you can apply for a license for the Full Edition, but this can take a couple of days. For BeebFPGA the Eduction Edition works fine.

On Linux the download is a tar file (e.g. Gowin_V1.9.11_linux.tar.gz) and can be unpacked anywhere you like. Once unpacked, you can run it with by adding it to your path.

Here's a crib for Linux:
```
mkdir -p ~/gowin/v1.9.11
cd ~/gowin/v1.9.11
wget https://cdn.gowinsemi.com.cn/Gowin_V1.9.11_linux.tar.gz
tar xf Gowin_V1.9.11_linux.tar.gz
```
(this actually seems to bypass the requirement to register, but it's polite to do so anyway)

# Building BeebFPGA

Make sure you have git installed:
```
sudo apt-get install git
```
Then clone the BeebFPGA github repository:
```
git clone -b dev-tang-debugger https://github.com/hoglet67/BeebFpga.git
```
Start Gowin EDA IDE:
```
export PATH=~/gowin/v1.9.11/IDE/bin:$PATH
gw_ide
```
In the IDE, select Open Project from the Quick Start panel, and navigate to one of the BeebPGA projects:
* The "No Debugger" project is at  ```~/BeebFpga/src/gowin/tang20k/tang20k_nodebugger/tang20k.gprj```
* The "Debugger" project is at  ```~/BeebFpga/src/gowin/tang20k/tang20k_debugger/tang20k.gprj```

The only difference between them is the "Debugger" project include the ICE-65C02 Debugger. This allows 6502 machine code programs to be debugged through a command-line serial interface (through the USB connection). The only disadvantage is this increases the build time.

Once the project is open:
- select the Process tab
- select the Click on the green circular arrow icon in the tool bar to start a build
- this takes a few minutes, so go and make a cup of tea

# Programming the hardware

There are three steps involved:
1. Programming the MS5351 Clock Generator
2. Programming the ROM Image
3. Programming the FPGA Bitstream

Do each of these in turn:

## Programming the MS5351 Clock Generator

BeebFPGA miminally needs a 27MHz clock on CLK0 of the MS5351. For the I2S and S/PDIF digital audio outputs, a second clock of 6.144MHz is needed on CLK1 of the MS5351. Ideally these clock should be configured so that they remain phase locked, which means manually setting the various parameters. This is straight forward.

To program the clock generator you need to connect to the serial port on the Tang Nano 20K (/dev/ttyUSB1 on Linux). The expected baud rate is 115,200 baud. To get to the TangNano20K> prompt, press ^X^C (Control-X Control-C).

To setup the clocks, enter the following commands:
```
TangNano20K />pll P0:30,18,25 D0@P0:28,4,9 D1@P0:125,0,1 O0@D0 O1@D1
TangNano20K />pll_clk -s
TangNano20K />reboot
```
This results in a ratio between the 27MHz and 6.144MHz clocks that is exactly 1125/256 and the clocks will remain phase locked.

If you just want to get the device setup, then feel free to skip to the next section.

So why are we not using the more well known pll_clk command:
```
TangNano20K />pll_clk O0=27M O1=6144K -s
TangNano20K />reboot
```
This will appear to work, but with pll_clk the parameters used to generate the clocks are selected by the SiPEED BL616 firmware. The ratio between the two clocks is only approximate, and over time they will drift.

Out of interest, the pll command cam me used to show the parameters that have been chosen:
```
	[ ON]D0@P0: 29,660213,1048575
	[ ON]D1@P0: 130,218453,1048575
```
The ratio here is (130 + 218453/1048575) / (29 + 660213/1048575) which is 1125.0000311552 / 256. That's an error of 27.6 parts per billion, which may not seem much. On a scope, one clock will be sliding past the other at 28ns per second. At this rate, a 48KHz audio sample (20.833ns) will be dropped every 744 seconds (12 minutes). Or worse, the sample will be corrupted causimg a audible click.

## Programming the Beeb ROM image

You need to first build the rom image:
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
This has built two ROM images, that differ only in whether they include the MMFS or the MMFS2 file system. If you are unfamiliar with the BBC machine, it's probably best to go with MMFS for now.

You now need to program one of the ROM images to address 0x500000 in the serial FLASH chip on the Tang Nano 20K.
There are two ways to do this:
* Using the Programmer part of the Gowin EDA
* Using the programmer_cli command line tool

Connect the Tang Nano 20K to your machine with the provided USB-C cable.

At this point, nothing else needs to be connected, but you might as well also connect a HDMI cable.

### Using the Programmer part of he Gowin EDA

In Gowin EDA, launch the programmer from the Tools/Programmer menu (or by clicking on the Programmer icon in the toolbar, or selecting the Programmer from the Process tab).

In the Programmer do the following:
- you should see a Cable Setting dialog box
- if the Gowin USB cable has been detected, click Save to acknowledge this
- if not, then click Query/Detect cable
- if this fails, you have a driver problem, so seek external guidance

Once the board is detected, you should once device line that starts with GW2AR. Click on the device line to select it.






you don't know what the difference

# Programming the FPGA Bitstream image

