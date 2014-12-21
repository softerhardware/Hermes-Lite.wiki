Quartus Setup
=============

The Hermes-Lite project currently uses [Altera's Quartus II Web Edition](https://www.altera.com/download/sw/dnl-sw-index.jsp). Be sure to download the free web edition, not the paid subscription edition. The BeMicro CV's Cyclone V and BeMicro SDK's Cyclone IV are supported by the free web edition. Altera has an excellent [Quick Start Guide](http://dl.altera.com/static/quick_start_guide/quick_start_guide_14.1_en.pdf) to guide you through the download and install process.

 * You must sign up for a free Altera account to download software. You can download and install multiple versions of Quartus with no worries.
 * A "Combined Files" download works well. If you want to download individual files, be sure to download support for Cyclone V (BeMicro CV) and/or Cyclone IV (BeMicro SDK).
  * If you never intend to compile the firmware, but only intend to program the binary firmware [bitfiles](https://github.com/softerhardware/Hermes-Lite/tree/master/rtl/bitfiles), you can download just the "Programming Software" available from the "Software Selector" near the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).
 * You must setup Altera's USB programming interface (USB-Blaster) driver. The USB-Blaster hardware is built-in to the BeMircos. For Linux driver setup, good instructions are [here](http://www.fpga-dev.com/altera-usb-blaster-with-ubuntu/) and [here](http://www.altera.com/download/drivers/dri-usb_b-lnx.html). For Windows, the driver install is part of the entire software install.
 * It can take a significant amount of time to synthesize, place and route the Hermes-Lite RTL. Install Quartus on your most capable computer. Also, once Quartus is running, go to Tools->Options->Internet Connectivity->TalkBack Options and "Enable sending TalkBack data to Altera." This trick enables use of multiple processors in the free web edition. 
 * To learn more about Quartus, take a look at the "Getting Started" links at the bottom of [Altera's download page](https://www.altera.com/download/sw/dnl-sw-index.jsp).


