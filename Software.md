# Debug with Software

After completion of the build, you need to determine which software platform to use for testing. There are both Windows and Linux/Android applications available. 

For Windows we have a PowerSDR version available on the TAPR web site called Open Hpsdr mRX PS v3.2.17. This is a normal windows install and there is documentation on how to run it available on the TAPR web site.

For Linux we have QTRadio, which is built from source. See for instructions - <http://napan.ca/ghpsdr3/index.php/Main_Page>

Another is g0orx.openhpsdr x86, is running on X86/Android in Oracle VirtualBox. You must install Oracle Virtualbox first. It is available for both Windows and Linux. Launch VirtualBox and then from within the VirtualBox application, install x86/Android as a guest OS in a virtual disk partition (which is actually a large file in the windows file system). Here is a tutorial on how to install x86/Android. 

http://www.fixedbyvonnie.com/2014/02/install-android-4-4-kitkat-windows-using-virtualbox/

I (John AC9HY) installed 4.4 and it ran well. You then boot Android and go thru the initial configuration steps. You can then install g0orx.openhdsdr from the play store. Running the app immediately starts looking for your hermes lite. Give it the IP address and you are off to the races...

Then there is KissKonsole, which runs native but has to be built from source on Linux, using Mono. Sid Boyce knows how to build this.

## How to start ghpsdr3-alex servers

hpsdr-server --hermes 0 --samplerate 96000 (but I think the recommended rate is 192000)

and

dspserver --hpsdr --lo 0 --nocorrectiq

<<< more to be added here >>>

## Transceiver Controls

F0r the 20150115 and later firmware, new controls are available using existing Hermes switches:

* AGC OFF: HPSDR Setup->HPSDR->Random Disabled
* AGC ON: HPSDR Setup->HPSDR->Random Enabled

* +32 dB gain: HPSDR Setup->HPSDR->Dither Disabled
* +0 dB gain: HPSDR Setup->HPSDR->Dither Enabled

Gain Slider: HPSDR Setup->Options->Hermes Step Attenuator Enabled
31 is the minimum and 0 is the maximum, each change in value is 1 dB. (It is this way to work with QtRadio...)

## TX Not Working but RX working fine? Checkout procedure using PowerSDR for Open Hpsdr mRX PS v3.2.17.

Verify in the following order. Known to work at 48kHz and 192 kHz.

1. You are testing at the TX balun/connector, T1 and P2, for transmit.
2. You have adequate 5V and measure 5V DC on leads 6 and 3 of T1 according to the schematic. https://github.com/softerhardware/Hermes-Lite/raw/master/frontend/basic/frontend.pdf
3. You have not swapped one of the bifilar pairs, 6 swapped with 5. If incorrect it results in no power out as there is cancelling.
4. Verify your balun is equivalent to the one specified in the frontend schematic.  
5. There is no short between TXP and TXN.
6. There is no termination resistor, R2 on Hermes-Lite schematic, between TXP and TXN.
7. J1 and J2 on the Hermes-Lite schematic are open.
8. PureSignal is disabled in PowerSDR.
9. The DA values are large enough to be turning on LEDs. The four LEDs farthest from the heartbeat indicate the amplitude of the signal. The two outermost of these LEDs indicate + and - clip respectively. The two inner LEDs indicate that the levels are good, near clip but not clipping. When I do tune on PowerSDR, I see only the two inner LEDs lighting.