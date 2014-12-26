
Hermes-Lite RTL
===============

This FPGA code is a port of the Hermes V2.5 code from openhpsdr.org. This FPGA code can be compiled with the Quartus II 13.1 Web Edition software from Altera. The project file is Hermes_Lite.qpf. New firmware may be downloaded to the BeMicro SDK via the USB ByteBlaster interface or using HPSDRProgrammerV2 once Hermes-Lite code has been flashed. The current firmware supports 1 receiver and 1 transmitter. The RTL can be massaged to fit 2 receivers and 1 transmitter. 

The directory myhdl contains [myhdl](http://myhdl.org) python code. Use ad9866_conv.py to convert it to python.

See the GitHub issues for this project for more details.

Questions for this page or another to address - AC9HY

1. Assuming that a person does not want to establish a local git repository, how can you download the firmware so that it can be compiled in Quartus.
2. How do you compile it, then how do you load it into the FPGA.
3. How do you test it?
4. What is the significance of the python statement above?

John

