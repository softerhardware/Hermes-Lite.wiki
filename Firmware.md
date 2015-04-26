
# Quartus Setup

The Hermes-Lite project currently uses [Altera's Quartus II Web Edition 14.1](https://www.altera.com/download/sw/dnl-sw-index.jsp) to synthesize, place and route the [RTL](http://en.wikipedia.org/wiki/Register-transfer_level). Be sure to download the free web edition, not the paid subscription edition. The BeMicro CV's Cyclone V and BeMicro SDK's Cyclone IV are supported by the free web edition. Altera has an excellent [Quick Start Guide](http://dl.altera.com/static/quick_start_guide/quick_start_guide_14.1_en.pdf) to guide you through the download and install process.

 * You must sign up for a free Altera account to download software. You can download and install multiple versions of Quartus with no worries.
 * A "Combined Files" download works well. If you want to download individual files, be sure to download support for Cyclone V (BeMicro CV) and/or Cyclone IV (BeMicro SDK).
  * If you never intend to compile the firmware, but only intend to program the binary firmware [bitfiles](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles), you can download just the "Programming Software" available from the "Software Selector" near the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).
 * You must setup Altera's USB programming interface (USB-Blaster) driver. The USB-Blaster hardware is built-in to the BeMicros. For Linux driver setup, good instructions are [here](http://www.fpga-dev.com/altera-usb-blaster-with-ubuntu/) and [here](http://www.altera.com/download/drivers/dri-usb_b-lnx.html). For Windows, the driver install is part of the entire software install.  With newer versions of Windows, you may have to force the driver install.
  * Go into the Windows device manager 
  * Find the usb device with a warning sign
  * Force it to install the driver. 
  * The driver was placed on the disk during the Quartus install but not actually installed. When you click install driver, have it look on the C drive (or wherever you installed Quartus) then it will find it.
 * For windows, you may need to install the Microsoft 2010 redistributable. 
 * It can take a significant amount of time to synthesize, place and route the Hermes-Lite RTL. Install Quartus on your most capable computer. Also, after Quartus is installed, go to *Tools->Options->Internet Connectivity->TalkBack Options* and *Enable sending TalkBack data to Altera*. This trick enables use of multiple processors in the free web edition to speed up some steps.
 * To learn more about Quartus, take a look at the "Getting Started" links at the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).

# BeMicro Programming

## Initial or Rescue Programming

If the your BeMicro's serial EEPROM has not been programmed with any Hermes-Lite firmware, or is corrupted, please follow these instructions.

 1. Make sure you have the desired firmware in the .jic format, JTAG indirect configuration file. You can find .jic files [on github](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles) or you can [create your own](#convert-to-jic).
 1. Connect your BeMicro with **no Hermes-Lite attached** to your computer via USB. 
 1. Open the Quartus programmer, *Tools->Programmer* and make sure it says "USB-Blaster" via the Hardware Setup button. If it doesn't, click the *Hardware Setup* button and select a USB-Blaster from the "Available hardware items" list. If there are no USB-Blaster available, verify that you have installed the required drivers.
 ![Quartus Programmer](pictures/quartus1.png)
 1. Click *Add File* and select your .jic file to program. You should see a screen similar to the one below.
 1. Check the lower *Program/Configure* checkbox to match what is seen below.
 ![Quartus Programmer](pictures/quartus2.png)
 1. Click *Start*. After a few minutes, you should see "100% (Successful)" in the Progress status box.

As seen in the picture, this procedure programs the BeMicro's onboard EPCS16 16 kbit EEPROM indirectly through the FPGA via JTAG. The EEPROM is nonvolatile and will retain the Hermes-Lite firmware after power down. Everytime the BeMicro is powered up, it loads firmware from this EEPROM.

## Update Programming

**NOTE: This procedure is no longer supported for SDK and never worked for CV. Use Initial/Rescue programming procedure for all updates to the firmware.**

Once your BeMicro has working Hermes-Lite firmware, it is possible to update the firmware over ethernet using the [HPSDRProgrammer](http://openhpsdr.org/download.php). 

 1. Make sure you have the desired firmware in the .rbf format, raw binary file.
You can find .rbf files [on github](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles) or you can [create your own](#compilation).
 1. Connect to ethernet and power up your BeMicro with or without a Hermes-Lite attached. This works best with a wired ethernet connection.
 1. Start the HPSDRProgrammer.
 1. Click the *Discover* button and the program should find your Hermes-Lite on the network as shown below.
 ![HPSDRProgrammer](pictures/hpsdrprogrammer1.png)
 1. Click the *Browse* button and select your .rbf file to program. 
 1. Click the *Program* button.
 ![HPSDRProgrammer](pictures/hpsdrprogrammer2.png)
 1. After a minute or two, it will rediscover your Hermes-Lite. Open *Tools->Status* or click on the box (status) tool to check for success. 

This procedure is also nonvoltile and programs the BeMicro's onboard EPCS16. Please note the following limitations when using the Hermes HPSDRProgrammer with a Hermes-Lite.

 1. This procedure only works with the BeMicro SDK. BeMicro CV users must always use the [Initial or Rescue programming](#initial-or-rescue-programming) procedure until this is fixed.
 2. You can not program a static IP address from this program yet. You must [edit the RTL](#configuration).
 3. You must power cycle or reset your Hermes-Lite for this firmware to take effect.

## Advanced Programming

It is safest to never connect your Hermes-Lite to the BeMicro if the BeMicro is connected to USB. This ensures that only one power supply (USB or Hermes-Lite) is active at a time. The previous two recommended procedures follow this guideline. The following advanced programming procedure is not required for normal use and should only be used if you have a specific need. 

It is possible to program the BeMicro's FPGA or EEPROM via USB while the Hermes-Lite is connected. To do this, think through how both the BeMicro and Hermes-Lite will be powered for both 5V and 3.3V. On the Hermes-Lite, J8 is provided to disconnect the BeMicro's 5V from the Hermes-Lite's 5V. This is usually shorted. Also, J7 connects the BeMicro's 3.3V to the Hermes-Lite. This is usually open except if you are powering the Hermes-Lite from the higher current capable BeMicro CV. Finally, J5 is provided on the Hermes-Lite to pull the BeMicro's PWREN# input low. This is usually shorted. On the BeMicro SDK, this disconnects the USB 5V from the main BeMicro 5V and disables the USB blaster. On the BeMicro CV, this has no effect. See the [hardware wiki page](Hardware) for more details.

# RTL Compilation

Please download a copy of the RTL if you plan to compile the RTL. The easiest way is to download a zip file by clicking the *Download ZIP* button on the [Hermes-Lite main github page](https://github.com/softerhardware/Hermes-Lite). If you plan to develop code, you can clone the git repository. In Linux, git is a standard tool and package. On Windows, you can use [cygwin](https://www.cygwin.com/) for a Linux-like shell-based git. Github also has [tools](https://windows.github.com/) and [help](https://help.github.com/).

## Open the Quartus Project

The Hermes-Lite RTL is organized as a Quartus project. Start Quartus 14.1 and use *File->Open Project* to navigate to and open the `Hermes-Lite/rtl/Hermes_Lite.qpf` project file. Within the Quartus project, variations to target different BeMicro boards (SDK or CV) and Hermes-Lite boards (v0.9 and v1.2) are organized as revisions. Use *Project->Revisions* to open the "Revisions" selection window and *select* and *Set Current* the revision you would like to work on. If you plan to make major changes or use an experimental Hermes-Lite board, you can create your own revision based on one of these provided revisions.

![QuartusRevisions](pictures/revisions1.png)

## Configuration

Before compiling the RTL, you can set certain configuration parameters. This is done by editing the wrappers files `Hermes-Lite/rtl/Hermes_Lite_CV.v` or `Hermes-Lite/rtl/Hermes_Lite_SDK.v` depending on your target BeMicro. These wrapper files contain RTL specific to the target BeMicro as well as top-level Verilog parameters. You can open the file directly from Quartus (Files tab in Project Navigator then double click file name) or with your favorite code editor. Below is relevant code from `Hermes_Lite_CV.v` starting around line 50.

```verilog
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

This is where you can change your MAC address (6 hexadecimal values) or specify a fixed IP (4 decimal values). If the IP parameter is set to all zeros as in this default case, the Hermes-Lite will obtain an IP address via DHCP. You can also specify the Hermes-Lite onboard clock frequency. This is to support older versions and should normally be left to 61440000 Hz. Finally, you can specify the number of receivers, currently 1 or 2. One receiver is useful to shorten the compile time if you are building the project frequently during development.

If you add new features to the RTL, please include a parameter to enable, disable or configure it in this top section of `Hermes_Lite_CV.v` and `Hermes_Lite_SDK.v`.

People familiar with Quartus might wonder why the Quartus GUI is not used to set Verilog parameters. Editing the parameters directly in the Verilog is preferred as the Quartus GUI has no readable way to specify the Verilog concatenation used for the MAC and IP parameters.

## Pin Assignments

You may need to alter the default FPGA pin assignments used. You can either edit the *.qsf file when not open in Quartus or from the Quartus GUI use *Assignments->Pin Planner*. There are several levels of name indirection to determine the final pin number you need. You will have to refer to the Hermes-Lite schematic as well as the [BeMicro CV documentation and schematics](http://www.alterawiki.com/wiki/Bemicro_cv) or the [BeMicro SDK documentation and schematics](http://www.alterawiki.com/wiki/BeMicro_SDK).

## Compilation

Once you've made your changes, save all changed files and start compilation by clicking on the *Start compilation* icon as shown below. After 5-60 minutes depending on your computer, the flow will complete with green check marks on the left side for all steps. There will be warnings but should not be any errors that stop the flow. 

![QuartusCompilation](pictures/quartuscompilation1.png)

The results of the compilation flow are in `Hermes-Lite/rtl/build`. All files in this directory are named after the revision that was built, e.g. Hermes_Lite12CV, and multiple builds may be in this directory. There are various report (`*.rpt`) and summary (`*.summary`) files. There are also FPGA programming files, `*.sof` and `*.rbf`. The `*.rbf` files can be used to program the BeMicro via the [update programming](#update-programming) procedure. Please follow the instructions in the next section if you need to create a `*.jic` programming file.

## Convert to JIC

To create a `.jic` programming file, select *File->Convert Programming Files* from within Quartus. The windows shown below should pop up. 

![QuartusConvert](pictures/quartusconvertprogrammingfile1.png)

In the "Convert Programming File" window that pops up, make these settings:

 1. Set *Programming file type:* to "JTAG Indirect Configuration File (.jic)."
 1. Set *Configuration device:* to "EPCS16."
 1. Set *File name:* to whatever name and location you like, or leave the default `output_file.jic`.
 1. In the "Input files to convert" section near the bottom, click on the *Flash Loader* line. This causes an "Add Device..." button to appear on the right. Click that and select *Device family* "Cyclone V" if you have a BeMicro CV or "Cyclone IV E" if you have a BeMicro SDK. The device family checkbox may not appear checked yet.
 1. Next, set *Device name* to "5CEFA2" if you have a BeMicro CV or "EP4CE22" if you have a BeMicro SDK. Shown below is the selection for a BeMicro CV.
 ![QuartusSelectDevice](pictures/quartusselectdevices1.png)
 1. Click on the *SOF Data* line in the "Input files to convert" area. This causes an "Add File..." button to appear on the right. Click that and select the `.sof` file you built in the `Hermes-Lite/rtl/build` subdirectory.
 1. The last step causes the file to be listed under "SOF Data" in the "Input files to convert" area. Click on the `.sof` file name. This causes a "Properties" button to appear on the right. Click that button and check the *Compression* check box in the small pop-up window.
 1. Click *Generate* to generate your `.jic` file.

This `.jic` can be used to program your BeMicro as described in [initial or rescue programming](#initial-or-rescue-programming).


# BeMicro Usage

One your BeMicro CV or SDK is programmed, it can be used in test mode even without a Hermes-Lite connected. See the [Software](Software) wiki page for more details. The BeMicro CV and SDK contain some user LEDs, buttons and switches which are used in the Hermes-Lite. The 8 User LEDS have the following meaning.

 * **LED1:** ADC Positive Clip
 * **LED2:** ADC Near Positive Clip
 * **LED3:** ADC Near Negative Clip
 * **LED4:** ADC Negative Clip
 * **LED5:** Ethernet RX for this MAC
 * **LED6:** Ethernet TX active
 * **LED7:** Hermes-Lite in Sync
 * **LED8:** Heartbeat with period just over 1 second

## BeMicro SDK

The *User* button on the BeMicro SDK will trigger an AD9866 reset when pressed. 

![BeMicroSDK1](pictures/bemicrosdk1.png)

## BeMicro CV

The LEDs are not numbered on the BeMicro CV, but follow the same order as the BeMicro SDK. The BeMicro CV also has a jumper to select between 2.5V and 3.3V IO. When connected to the Hermes-Lite, it should be in the 3.3V position as shown.

![BeMicroCV1](pictures/bemicrocv1.png)
