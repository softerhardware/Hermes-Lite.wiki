
# Test Mode

To be added.

# PowerSDR

For Windows users, [PowerSDR](http://openhpsdr.org/wiki/index.php?title=PowerSDR) will work with the Hermes-Lite. PowerSDR is used primarily with the [FLEX SDRs](http://www.flexradio.com/amateur-products/flex-series/powersdr/) but has been ported to the Hermes by the [openHPSDR](http://openhpsdr.org/) team. You can download the latest version that works with the Hermes and Hermes-Lite from [here](http://openhpsdr.org/wiki/index.php?title=PowerSDR). You can find good existing documentation on how to use PowerSDR and Hermes with PowerSDR on the internet. Please use those resources for more details as this wiki page only documents Hermes-Lite specific setup and use.

During install, you may be asked what radio model you have. Please specify Hermes with no Alex.

## Hardware Config

Open PowerSDR once it is installed and navigate to the *Setup->General->Hardware Config* pane. Please make sure you settings match what is shown below. Note that "Limit Stiched Receivers" to "1-Receiver" is enabled. Since the Hermes-Lite has 2 receivers rather than 4, the stiching functionality will not work. Also note that "Alex" and "Pure Signal" are both currently disabled. Future Hermes-Lite may support these options. 

![PowerSDR1](pictures/hardwareconfig.png)

## HPSDR

Switch to the next tab, *Setup->General->HPSDR*. As shown below, adjust the "MaxRXFreq" to 30.72 MHz, half of the 61.44 MHz Hermes-Lite sampling rate. The "Dither" and "Random" Hermes options have been repurposed for the Hermes-Lite as they are specific to the LTC2208 found only on the Hermes.

 * Dither enabled reduces the Hermes-Lite's LNA gain by 32dB. The default is to have this enabled. This option works in conjuction with the step attenuator control described later.
 * Random enabled turns on the Hermes-Lite's AGC. The AGC increases the gain until ADC clipping just starts or a maximum of +28 dB. All other gain settings are ignored when the AGC is enabled. Uncheck this box to turn off the AGC and then control the gain manually via Dither and the step attenuator.

![PowerSDR2](pictures/hpsdr.png)

## Options

Switch to the next tab, *Setup->General->Options*. Make sure that "Enable Attenuator" is checked under "Hermes Step Attenuator" seen on the right below. This enables you to adjust the Hermes-Lite's LNA from -12dB to +48dB in 1dB increments as described later.

![PowerSDR3](pictures/options.png)

## RX Sample Rate

Next, open the *Setup->Audio->Primary* tab. This is where you can change the bandwidth of the Hermes-Lite receivers. In the picture below, the "Sample Rate" is set to 384000 Hz. 

![PowerSDR4](pictures/audioprimary.png)

## Main Single RX Display

Apply all your setup changes and close the setup window so that just the main window is displayed. Turn the radio on by clicking on the power button identified by a red arrow in the upper left corner as shown below. Your Hermes-Lite should be discovered on the network and you should see spectrum displayed. If not, check that you have DHCP on your network or the Hermes-Lite fixed IP is setup correctly. Next, to hear audio, enable VAC1 as identified by a red arrow near the bottom as shown below. Unlike the Hermes, the Hermes-Lite has no onboard audio DAC so virtual audio must always be used. Next, to see the full spectrum from RX1, slide the zoom control in the middle of the screen completely to the left. Finally, if the AGC is off, "Random" unchecked in *Setup->General->HPSDR*, you can control the Hermes-Lite's LNA gain by using the step attenuator, "S-ATT", identified on the bottom left with a red arrow. A table containing all possible LNA gain settings appears next.

![PowerSDR5](pictures/main1.png)

## Step Attenuator (S-ATT) to LNA Gain Mapping

If the AGC is off, "Random" unchecked in *Setup->General->HPSDR*, you can control the Hermes-Lite's LNA gain by using the step attenuator, 
"S-ATT" on main screen, in combination with "Dither" found in *Setup->General->HPSDR* as seen in the table below. The default setting is +19dB, which matches closely the default +20dB gain block in the Hermes. In typical use, Dither is kept checked and S-ATT is used to adjust gain from -12dB to + 19dB. 

| LNA Gain | S-ATT | Dither |
| -------- | ----- | ------ |
|   -12 dB |    31 |    Yes |
|   -11 dB |    30 |    Yes |
|   -10 dB |    29 |    Yes |
|    -9 dB |    28 |    Yes |
|    -8 dB |    27 |    Yes |
|    -7 dB |    26 |    Yes |
|    -6 dB |    25 |    Yes |
|    -5 dB |    24 |    Yes |
|    -4 dB |    23 |    Yes |
|    -3 dB |    22 |    Yes |
|    -2 dB |    21 |    Yes |
|    -1 dB |    20 |    Yes |
|     0 dB |    19 |    Yes |
|    +1 dB |    18 |    Yes |
|    +2 dB |    17 |    Yes |
|    +3 dB |    16 |    Yes |
|    +4 dB |    15 |    Yes |
|    +5 dB |    14 |    Yes |
|    +6 dB |    13 |    Yes |
|    +7 dB |    12 |    Yes |
|    +8 dB |    11 |    Yes |
|    +9 dB |    10 |    Yes |
|   +10 dB |     9 |    Yes |
|   +11 dB |     8 |    Yes |
|   +12 dB |     7 |    Yes |
|   +13 dB |     6 |    Yes |
|   +14 dB |     5 |    Yes |
|   +15 dB |     4 |    Yes |
|   +16 dB |     3 |    Yes |
|   +17 dB |     2 |    Yes |
|   +18 dB |     1 |    Yes |
|   +19 dB |     0 |    Yes |
|   +20 dB |    31 |    No  |
|   +21 dB |    30 |    No  |
|   +22 dB |    29 |    No  |
|   +23 dB |    28 |    No  |
|   +24 dB |    27 |    No  |
|   +25 dB |    26 |    No  |
|   +26 dB |    25 |    No  |
|   +27 dB |    24 |    No  |
|   +28 dB |    23 |    No  |
|   +29 dB |    22 |    No  |
|   +30 dB |    21 |    No  |
|   +31 dB |    20 |    No  |
|   +32 dB |    19 |    No  |
|   +33 dB |    18 |    No  |
|   +34 dB |    17 |    No  |
|   +35 dB |    16 |    No  |
|   +36 dB |    15 |    No  |
|   +37 dB |    14 |    No  |
|   +38 dB |    13 |    No  |
|   +39 dB |    12 |    No  |
|   +40 dB |    11 |    No  |
|   +41 dB |    10 |    No  |
|   +42 dB |     9 |    No  |
|   +43 dB |     8 |    No  |
|   +44 dB |     7 |    No  |
|   +45 dB |     6 |    No  |
|   +46 dB |     5 |    No  |
|   +47 dB |     4 |    No  |
|   +48 dB |     3 |    No  |
|   +48 dB |     2 |    No  |
|   +48 dB |     1 |    No  |
|   +48 dB |     0 |    No  |


## Main Dual RX Display

To enable the second receiver, click on the "RX2" button in the top left corner. To hear the second receiver, you must enable "VAC2" near the bottom left. You can enable/disable "VAC1" or "VAC2" to listen to either receiver, or you can adjust the each receiver's AF gain on the left of the main display.

![PowerSDR6](pictures/main2.png)


## S-Meter Calibration 

 * Set main screen attenuator, S-ATT, to 0, enable Dither and disable AGC (Random)
 * Go to *Setup->General->Calibration*
 * Connect and set signal generator to 10MHZ @-70 (for s9)
 * Click start under "Level Cal."
 * Display gives bar graph to indicate status


## TX Debug

TX Not Working but RX working fine? Checkout procedure using PowerSDR. Verify in the following order. Known to work at 48kHz and 192 kHz.

1. You are testing at the TX balun/connector, T1 and P2, for transmit.
2. You have adequate 5V and measure 5V DC on leads 6 and 3 of T1 according to the schematic. https://github.com/softerhardware/Hermes-Lite/raw/master/frontend/basic/frontend.pdf
3. You have not swapped one of the bifilar pairs, 6 swapped with 5. If incorrect it results in no power out as there is cancelling.
4. Verify your balun is equivalent to the one specified in the frontend schematic.  
5. There is no short between TXP and TXN.
6. There is no termination resistor, R2 on Hermes-Lite schematic, between TXP and TXN.
7. J1 and J2 on the Hermes-Lite schematic are open.
8. PureSignal is disabled in PowerSDR.
9. The DA values are large enough to be turning on LEDs. The four LEDs farthest from the heartbeat indicate the amplitude of the signal. The two outermost of these LEDs indicate + and - clip respectively. The two inner LEDs indicate that the levels are good, near clip but not clipping. When I do tune on PowerSDR, I see only the two inner LEDs lighting.

## Virtual Audio Cables

PowerSDR can be used with WSPR, PSK, JT-65 and JT-9 via virtual audio cables. [VB-Audio](http://vb-audio.pagesperso-orange.fr/Cable/index.htm) is a source of free virtual audio cables. 


# OpenHPSDR Android Application

It is also possible to use your Hermes-Lite with the OpenHPSDR Android application. John Melton describes this application in his [January 7, 2015 blog entry](http://g0orx.blogspot.com/). You can find this free application at the Google Play Store if you search for openHPSDR. 

## Configuration

Discovery should find your Hermes-Lite and list a Hermes. As the instruction say, hold your finger on the listed Hermes device to configure. Configuration is limited with this application. In particular, there is no way to make fine adjustments to the LNA gain settings.

 * Set radio to "Hermes board only"
 * Set Dither on
  * Dither off will add +32dB which is too much
 * Set Random on for AGC or off for no AGC
 * Set Preamp on 
  * Preamp has no effect on the Hermes-Lite, but does appear to alter the gain settings of the application itself
 * If you experience audio distortion while running, tap configure and reduce the AF gain
  * For strong AM stations, you may need to reduce this all the way down to 3%

## VirtualBox

It is possible to run this Android application within a virtual machine on a regular Windows or Linux PC. You must install [VirtualBox](https://www.virtualbox.org/) and then install x86/Android as a guest OS in a virtual disk partition. Follow [this tutorial](http://www.fixedbyvonnie.com/2014/02/install-android-4-4-kitkat-windows-using-virtualbox/) to install Android KitKat.



# Ghpsdr3-alex and QtRadio


For Linux we have QTRadio, which is built from source. See for instructions - <http://napan.ca/ghpsdr3/index.php/Main_Page>

hpsdr-server --hermes 0 --samplerate 96000 (but I think the recommended rate is 192000)

and

dspserver --hpsdr --lo 0 --nocorrectiq


# Other Software


Then there is KissKonsole, which runs native but has to be built from source on Linux, using Mono. Sid Boyce knows how to build this.


