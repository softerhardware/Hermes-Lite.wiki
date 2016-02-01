
# Si510 and VersaClock 5 Phase Noise Measurements by KE5FX

John Miles, [KE5FX](http://www.ke5fx.com), has kindly measured phase noise of the Si510 and VersaClock 5 for the Hermes-Lite project. You can find some of this other measurements [here](http://www.cliftonlaboratories.com/si570_kit_from_k5bcq.htm#Phase_Noise) and [here](http://nt7s.com/2014/11/si5351a-investigations-part-7). Thank you, John!

## 61.440 MHz

Since I had spare 61.440 MHz SI510 parts, I put together a test board and setup config files for the VersaClock evaulation board for 61.440 MHz. Below are the results. The VersClock evaluation board is using the onboard 25 MHz reference oscillator. There are two plots for the VersaClock 5. Plot 61440a in blue is the most precise divider, but may result in more spurs. Plot 61440b uses simpler fractional dividers for less spurs at the expense of frequency accuracy.

![p61440](pictures/pn/p61440.png)


## 79.872 MHz

Below is a plot for 79.872 MHz, the target frequency for version 2.0. Again, plot a in blue is the most precise divider and plot b uses a simpler fractional divider. Noise is a bit higher as the output frequency is increased. These plots should be compared to similar plots in the [VersaClock 5 datasheet]() and [VersaClock 6 datasheet](). These parts are pin compatible. Builders desiring the lowest phase noise can opt for the VersaClock 6.


![p79872](pictures/pn/p79872.png)


## 79.872 MHz Assuming 10 MHz Reference

Although we did not measure with a 10 MHz reference, the plot below uses the same PLL settings to generate a 79.872 MHz clock with a 10 MHz reference. The actual output with the 25 MHz reference is nearly 200 MHz. I believe the increased phase noise at this frequency is primarily from the increased output frequency.


![p19968](pictures/pn/p19968.png)


## All Test Frequencies

![pall](pictures/pn/pall.png)


## Misc

John also provided a plot comparing against some other generators as well as comments below.

You can assume the spurs are real, at these levels.  Most sources other than simple standalone oscillators will have a few spurs here and there, especially when fractional-N synthesizers are involved.  The oscillator manufacturer has little incentive to reduce spurious content below what's needed by their customers.  Once the relevant mask tests are passed, everybody goes home happy.
 
Beyond 1 kHz, these parts don't look too bad next to some higher-quality sources:

![pjohn](pictures/pn/pjohn.jpg)

Most of the noise is probably due to the onboard crystal oscillator rather than the synthesizer chip itself.  The spurs likely originate within the chip.
 
It's hard to say whether the IDT part is really that much better than the SiLabs part.   If it were possible to drive the Si510 with a better external crystal oscillator, it might do just as well, or even better.  As it stands, the inability to (easily) phase-lock the Si510 to an external source puts it at a disadvantage.



# VersaClock 6 Phase Noise Measurements by W6EDY

I also asked IDT support for phase noise plots for the particular scenarios we are considering for Hermes-Lite V2. It was a pleasant surprise when Eddy van Keulen, W6EDY and IDT engineer, responded to my request. He provided the following plots for the VersaClock 6 with 25 MHz and 10 MHz references.

## 79.872 MHz with 25 MHz Reference

Below is the phase noise plot for generating 79.872 MHz with a 25 MHz reference. Eddy felt that this was a good result. It does agree with the IDT datasheet and follow a similar shape to what John Miles reported. The Agilent (Keysight) E5052 analyzers used by IDT are a standard in the frequency control industry. Note also that Eddy measured out to 10 MHz and revealed additional spurs. These are hopefully of low enough amplitude to not show up with the Hermes-Lite.

![idt25](pictures/pn/idt25.png)


## 79.872 MHz with 10 MHz Reference

Below is the phase noise plot for generating 79.872 MHz with a 10 MHz reference. Eddy considered this a bad result given the -64.7 dBc spur at 10 MHz. He recommended the 25 MHz, or better yet a 26 MHz reference oscillator as they are commonly used in the cell phone industry. You can see that 79.872/26.0=3.072 is a simpler fraction than 79.872/25.0=3.19488.

This spur at 10 MHz with a 10 MHz reference means that it is not a good idea to drive the VersaClock directly with an external 10 MHz rubidium standard. A higher frequency standard must be used, or we can lock it to the 10 MHz reference via a digital controlled VCXO-style loop implemented in the FPGA.

This spur at 10 MHz also makes you wonder if there is always a bad spur at the reference clock frequency. To test this, I generated 79.872 MHz with my VersaClock 5 evaluation board, transmitted at 3.6 MHz, and looked for additional spurs at 28.6 MHz. Fortunately, I did not find any.

![idt10](pictures/pn/idt10.png)




