
# Quartus Setup


The Hermes-Lite project currently uses [Altera's Quartus II Web Edition 14.1](https://www.altera.com/download/sw/dnl-sw-index.jsp) to synthesize, place and route the [RTL](http://en.wikipedia.org/wiki/Register-transfer_level). Be sure to download the free web edition, not the paid subscription edition. The BeMicro CV's Cyclone V and BeMicro SDK's Cyclone IV are supported by the free web edition. Altera has an excellent [Quick Start Guide](http://dl.altera.com/static/quick_start_guide/quick_start_guide_14.1_en.pdf) to guide you through the download and install process.

 * You must sign up for a free Altera account to download software. You can download and install multiple versions of Quartus with no worries.
 * A "Combined Files" download works well. If you want to download individual files, be sure to download support for Cyclone V (BeMicro CV) and/or Cyclone IV (BeMicro SDK).
  * If you never intend to compile the firmware, but only intend to program the binary firmware [bitfiles](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles), you can download just the "Programming Software" available from the "Software Selector" near the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).
 * You must setup Altera's USB programming interface (USB-Blaster) driver. The USB-Blaster hardware is built-in to the BeMircos. For Linux driver setup, good instructions are [here](http://www.fpga-dev.com/altera-usb-blaster-with-ubuntu/) and [here](http://www.altera.com/download/drivers/dri-usb_b-lnx.html). For Windows, the driver install is part of the entire software install.
 * It can take a significant amount of time to synthesize, place and route the Hermes-Lite RTL. Install Quartus on your most capable computer. Also, after Quartus is installed, go to Tools->Options->Internet Connectivity->TalkBack Options and "Enable sending TalkBack data to Altera." This trick enables use of multiple processors in the free web edition to speed some steps up.
 * To learn more about Quartus, take a look at the "Getting Started" links at the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).


# BeMicro Programming

## Initial or Rescue Programming

If the your BeMicro's serial EEPROM has not been programmed with any Hermes-Lite firmware, or is corrupted, please follow these instructions.

 1. Make sure you have the desired firmware in the .jic format, JTAG indirect configuration file. You can find .jic files [on github](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles) or you can create your own.
 1. Connect your BeMicro with *no Hermes-Lite* to your computer via USB. 
 1. Open the Quartus programmer (Tools->Programmer) and make sure it says "USB-Blaster" via the Hardware Setup button. If it doesn't, click the "Hardware Setup" button and select a USB-Blaster from the "Available hardware items" list. If there are no USB-Blaster available, verify that you have installed the required drivers.
 ![Quartus Programmer](pictures/quartus1.png)
 1. Click "Add File" and select your .jic file to program. You should see a screen similar to the one below.
 1. Check the lower "Program/Configure" checkbox to match what is seen below.
 ![Quartus Programmer](pictures/quartus2.png)
 1. Click "Start." After a few minutes, you should see "100% (Successful)" in the Progress status box.

 As seen in the picture, this procedure programs the BeMicro's onboard EPCS16 16 kbit EEPROM indirectly through the FPGA via JTAG. The EEPROM is nonvolatile and will retain the Hermes-Lite firmware after power down. Everytime the BeMicro is powered up, it loads firmware from this EEPROM.

## Update Programming

Once your BeMicro has working Hermes-Lite firmware, it is possible to update the firmware over ethernet using the [HPSDRProgrammer](http://openhpsdr.org/download.php). 

 1. Make sure you have the desired firmware in the .rbf format, raw binary file.
You can find .jic files [on github](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles) or you can create your own.
 1. Connect to ethernet and power up your BeMicro with or without a Hermes-Lite attached. This works best with a wired ethernet connection.
 1. Start the HPSDRProgrammer.
 1. Click the "Discover" button and the program should find your Hermes-Lite on the network as shown below.
 ![HPSDRProgrammer](pictures/hpsdrprogrammer1.png)
 1. Click the "Browse" button and select your .rbf file to program. 
 1. Click the "Program" button.
 ![HPSDRProgrammer](pictures/hpsdrprogrammer2.png)
 1. After a minute or two, it will rediscover your Hermes-Lite. Open Tools->Status or click on the box (status) tool to check for success. 

 This procedure is also nonvoltile and programs the BeMicro's onboard EPCS16. Please note the following limitations when using this Hermes program with a Hermes-Lite.

 1. This procedure only works with the BeMicro SDK. BeMicro CV users must always use the [Initial or Rescue programming](#wiki-Initial-or-Rescue-Programming) procedure until this is fixed.
 2. You can not program a static IP address from this program yet. You must edit the RTL LINKMISSING.
 3. You must power cycle or reset your Hermes-Lite for this firmware to take effect.

## Advanced Programming

It is safest to never connect your Hermes-Lite to the BeMicro if the BeMicro is connected to USB. This ensures that only one power supply (USB or Hermes-Lite) is active at a time. The previous two recommended procedures follow this guideline. This advanced programming procedure is not required for normal use and should only be used if you have a specific need. 

It is possible to program the BeMicro's FPGA or EEPROM via USB while the Hermes-Lite is connected. To do this, think through how both the BeMicro and Hermes-Lite will be powered for both 5V and 3.3V. On the Hermes-Lite, J8 is provided to disconnect the BeMicro's 5V from the Hermes-Lite's 5V. This is usually shorted. Also, J7 connects the BeMicro' 3.3V to the Hermes-Lite. This is usually open except when powering the Hermes-Lite from the higher current capable BeMicro CV. Finally, J5 is provided on the Hermes-Lite to pull the BeMicro's PWREN# input low. This is usually shorted. On the BeMicro SDK, this disconnects the USB 5V from the main BeMicro 5V and disables the USB blaster. On the BeMicro CV, this has not effect. See LINKMISSING for more details.

# RTL Compilation

Please download a copy of the RTL if you plan to compile the RTL. The easiest way is to download a zip file by clicking the "Download ZIP" button on the [Hermes-Lite main github page](https://github.com/softerhardware/Hermes-Lite). If you plan to develop code, you can clone the git repository. In Linux, git is a standard tool and package. On windows, I use [cygwin](https://www.cygwin.com/) for a Linux-like shell-based git. Github also has [tools](https://windows.github.com/) and [help](https://help.github.com/).

## Open the Quartus Project

The Hermes-Lite RTL is organized as a Quartus project. Start Quartus 14.1 and use File->Open Project to navigate to and open the Hermes-Lite/rtl/Hermes_Lite.qpf project file. Within the Quartus project, variations to target differnet BeMicro boards (SDK or CV) and Hermes-Lite boards (v0.9 and v1.2) are organized as revisions. Use Project->Revisions to open the Revisions selection window and select and Set Current the revision you would like to work on. If you plan to make major changes or use an experimental Hermes-Lite, you can create your own revision based on one of these provided revisions.

![QuartusRevisions](pictures/revisions1.png)

## Configuration

Before compiling the RTL, you can set certain configuration parameters. This is done by editing the wrappers files Hermes-Lite/rtl/Hermes_Lite_CV.v or Hermes-Lite/rtl/Hermes_Lite_SDK.v depending on your target BeMicro. These wrapper files contain RTL specific to the target BeMicro as well as top-level Verilog parameters. You can open the file directly from Quartus (Files tab in Project Navigator then double click file name) or with your favorite code editor. Below is relevant code from Hermes_Lite_CV.v starting around line 50 of Hermes_Lite_CV.v.

```
// PARAMETERS

// Ethernet Interface
parameter MAC = {8'h00,8'h1c,8'hc0,8'ha2,8'h22,8'h5c};
parameter IP = {8'd0,8'd0,8'd0,8'd0};

// ADC Oscillator
//61440000 or 73728000
parameter CLK_FREQ = 61440000;

// Number of Receivers
parameter NR = 2; // number of receivers to implement
```

This is where you can change your MAC address (6 hexadecimal values) or specify a fixed IP (4 decimal values). If the IP parameter is set to all zeros as in this default case, the Hermes-Lite will obtain an IP address via DHCP. You can also specify the Hermes-Lite onboard clock frequency. This is to suppot older versions and should normally be left to 61440000 Hz. Finally, you can specify the number of receivers, currently 1 or 2. One receiver is useful to shorten the compile time if you are building the project frequently during development.

If you add new features to the RTL, please include a parameter to enable/disable/configure it in this portion of Hermes_Lite_CV.v and Hermes_Lite_SDK.v.

People familiar with Quartus might wonder why the Quartus GUI is not used to set Verilog parameters. Editing the parameters directly in the Verilog is preferred as the Quartus GUI has no readable way to specify the Verilog concatenation used for the MAC and IP parameters.

## Compilation

Once you've made your changes, save all changed files and start compilation by clicking on the icon shown below. After 5-60 minutes depending on your computer,  







