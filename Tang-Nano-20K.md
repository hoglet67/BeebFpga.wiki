# Introduction

This thread contains a few notes to help you get up and running with BeebFPGA on the Tang Nano 20K

# Latest version

BeebFPGA for the Tang Nano 20K is still in development. The latest code can be found on the dev-tang-debugger branch:
https://github.com/hoglet67/BeebFpga/tree/dev-tang-debugger

There isn't yet an officicial release, so you will need to build it from source using the Gowin IDE.

# Programming the MS5351 Clock Generator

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

# Programming the Beeb ROM image

# Programming the FPGA Bitstream image

