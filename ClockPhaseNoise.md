
# Si510 and VersaClock 5 Phase Noise Measurements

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

![pjohn](pictures/pn/pjohn.png)

Most of the noise is probably due to the onboard crystal oscillator rather than the synthesizer chip itself.  The spurs likely originate within the chip.
 
It's hard to say whether the IDT part is really that much better than the SiLabs part.   If it were possible to drive the Si510 with a better external crystal oscillator, it might do just as well, or even better.  As it stands, the inability to (easily) phase-lock the Si510 to an external source puts it at a disadvantage.



