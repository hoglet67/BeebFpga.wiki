# PYNQ-Z2 BeebFpga target

## Features

## Building from source

Important: These instructions are for Vivado 2019.1 and will NOT work with later versions, because Xilinx have replaced the SDK with a new tool called Vitis. Vivado 2019.1 can be downloaded from here:
https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive.html

### In a Bash shell

Start by cloning the BeebFpga project from git:
```
git clone git@github.com:hoglet67/BeebFpga.git
```
Checkout the dev branch:
```
cd BeebFpga
git checkout dev
```

Change directory to PYNZ-Z2 project:
```
cd xilinx/bbc_master_pynqz2/
```
(This makes using the TCL console earier)

Start Vivado:
```
source /tools/Xilinx/Vivado/2019.1/settings64.sh 
vivado
```

### In VIVADO

File/Project/Open and select bbc_master_pynqz2.xpr and click Open

In the TCL console tab at the bottom:
```
source create_ps_block.tcl
```

(This will create the ProcessingSystemOnly block, which saves me checking a load of files into git)

File/Close Block Diagram

In the PROJECT MANAGER panel, click Generate Bitstream.

This will:
- regenerate all IP (WatchEvents and ProcessingSystemOnly)
- sythesise the design
- implement the design
- generate the bitstream

It takes about 15-20 minutes on my elderly workstation.

When the build completes, click Cancel to dismiss the popup

File/Export/Export Hardware... and make sure Include Bitstream is ticked.

(This creates a hardware definition file for the SDK that includes the bitstream)

File/Launch SDK

### In the SDK

File/Open Projects From File System...

Click Directory, then navigate to the BeebFpga/xilinx/bbc_master_pynqz2/bbc_master_pynqz2.sdk directory

It should find 7 projects; click Deselect All, then manually select:
```
bbc_master_pynqz2.sdk/BeebFpgaApp
bbc_master_pynqz2.sdk/BeebFpgaApp_bsp
bbc_master_pynqz2.sdk/BeebFpgaLoader
bbc_master_pynqz2.sdk/BeebFpgaLoader_bsp
```
You'll see some errors, but wait a while for the workspace to rebuild and these errors should go away.

In the Project Explorer panel, right click on BeebFpgaApp and select Create Boot Image. The default settings should be correct, so don't change anything. Click Create Image

The BOOT.bin file is created in:
```
BeebFpga/xilinx/bbc_master_pynqz2/bbc_master_pynqz2.sdk/BeebFpgaApp/bootimage/BOOT.bin
```
BOOT.bin is the completed build of BeebFpga that includes:
- a first stage boot loader (BeebFpgaLoader)
- a FPGA bit file
- a second stage application (BeebFpgaApp)

Currently all BeebFpgaApp does is to cross-connect the two Zynq Processing System UARTs, so that you can interact with the ICE Debugger over the USB UART.

## Programming BeebFpga into the PYNQ-Z2

The PYNQ-Z2 can boot from the SD card or the QSPI FLASH.

There is a jumper marked SD|QSPI|JTAG which selects the boot mode.

Set this appropriately.

### Booting from SD Card

Select the left position for the boot mode jumper.

Copy BOOT.bin to the root of a FAT32 formatted SD card.

Put the SD card into the PYNZ-Z2.

Power cycle the PYNQ-Z2.

### Booting from SD Card

Select the middle position for the boot mode jumper.

Power up the PYNC-Z2, and after a couple second you should see the Beeb boot screen on HDMI.

In the SDK, select Xilinx/Program Flash

In the dialog box, next to Image File, select Browse, locate BOOT.bin, then click OK 
Power cycle the PYNQ-Z2.

(BeebFpga/xilinx/bbc_master_pynqz2/bbc_master_pynqz2.sdk/BeebFpgaApp/bootimage/BOOT.bin)

In the dialog box, next to Image File, select Browse, then locate BeebFpgaLoader.elf, then click OK

(BeebFpga/xilinx/bbc_master_pynqz2/bbc_master_pynqz2.sdk/BeebFpgaLoader/Debug/BeebFpgaLoader.elf

Make sure Verify after Flash is ticked

This takes a minute or so.

Power up the PYNC-Z2, and after a couple second you should see the Beeb boot screen on HDMI.
