
# Hermes-Lite Software Development

If software is developed or customized for the Hermes-Lite, it should strive to implement the [Hermes data protocol](http://openhpsdr.org/support/Ozy/USB_protocol_V1.57.pdf) and the [Metis protcol](http://svn.tapr.org/filedetails.php?repname=OpenHPSDR+Main&path=%2Ftrunk%2FMetis%2FDocumentation%2FMetis-+How+it+works_V1.31.pdf). Not all functionality of the Hermes is covered. Please refer to the protocol coverage section below for more details. There are plans to cover more of the Hermes protocol captured on [github issues](https://github.com/softerhardware/Hermes-Lite/issues). The short list of planned additions is as follows:

 * TX gain
 * ADC overflow
 * AD9866 LPF adjustment J16 and/or alex band selection
 * ALEX header as a parameterized option
 * Direct audio as a parameterized option

 All of these planned options fit in with the Hermes protocol without change. Some planned additions will change the behavior of the Hermes-Lite:

 * DIP switch to send different BOARD_ID or watermark to differentiate Hermes from Hermes-Lite
 * DIP switch to select half duplex or full duplex
  * The full duplex selection exists in the protocol but software defaults to full duplex without user choice

Since the Hermes-Lite uses a different hardware platform, AD9866, some of the Hermes LTC2208 features are repurposed for the Hermes-Lite. Software that is aware of the Hermes-Lite can use the differentiating feature described above to implement these Hermes-Lite specific features.

 * Step attenuator and Dither is used to control the LNA in 1 dB increments as seen in the table on the [Software](Software) wiki page
 * Random is used to control the AGC as described on the [Software](Software) wiki page



# Hermes-Lite Protocol Coverage

This page describes what portions of [Hermes data protocol](http://openhpsdr.org/support/Ozy/USB_protocol_V1.57.pdf) the Hermes-Lite adheres to. This description follows the same order as the [Hermes data protocol](http://openhpsdr.org/support/Ozy/USB_protocol_V1.57.pdf) document.

## Protocol - From HPSDR to PC

### EP4

Bandscope data is not generated in the Hermes-Lite.

### EP6

For software compatibility, the Hermes-Lite uses the same packet structure as the Hermes to send data to the PC. IQ samples are the same as the Hermes. Mic/Line samples, M1 and M0, are present in the packet but set to 0. 

### Command & Control

#### C0[2:0]

PTT, DASH and DOT read 0

#### C0[7:3]==0000

 * C1 - LT2208 overload is 0, IO1 through IO4 are 1
 * C2 - Mercuy software serial number set to 0 as in Hermes
 * C3 - Penelope software serial number set to 0 as in Hermes
 * C4 - Hermes software serial number set to 25

#### C0[7:3]==0001

 * C1,C2 - AIN5 reads 200
 * C3,C4 - AIN1 reads 0

#### C0[7:3]==0010

 * C1,C2 - AIN2 reads 0
 * C3,C4 - AIN3 reads 0

#### C0[7:3]==0011

 * C1,C2 - AIN4 reads 0
 * C3,C4 - AIN6 reads 1000

#### C0[7:3]==0100

 * C1,C2,C3,C4 - Set to 0 as in Hermes
 
## Protocol - From PC to HPSDR

For software compatibility, the Hermes-Lite uses the same packet structure as the Hermes to receive data from the PC. IQ samples are the same as the Hermes. Left and right audio samples are present in the packet but ignored.

### Command & Control

#### C0[0]

MOX switches between TX and RX and appears as PTT# on the frontend connector

#### C0[7:1]==0000000

##### C1
 
 * [7:2] Ignored as in Hermes
 * [1:0] Speed is implemented

##### C2

 * [7:1] 7 bits of user output implemented
 * [0] Normal or Class E mode is ignored

##### C3 

 * [7:5] Alex ignored
 * [4] Random repurposed as RX ADC AGC enable: 1/0 is enabled/disabled
 * [3] Dither repurposed as RX LNA +32dB gain: 0/1 is +32/+0dB
 * [2] Preamp ignored
 * [1:0] Alex ignored

##### C4

 * [7:6] Ignored as in Hermes
 * [5:3] Number of IQ channels
 * [2] Duplex ignored except for combining TX/RX frequency
 * [1:0] Alex ignored

#### C0[7:1]==0000001 to C0[7:1]==0001000

Frequency selection as in Hermes

#### C0[7:1]==0001001

##### C1

 * [7:0] Drive level ignored

##### C2

 * [7] VNA has stub implementation but needs full duplex
 * [6] Alex ignored
 * [5:2] Hermes filter and tuner select ignored
 * [1] Mic/Line ignored
 * [0] Mic boost ignored

##### C3

Alex ignored

##### C4

Alex ignored

#### C0[7:1]==0001010

##### C1

Ignored as in Hermes

##### C2 

 * [7] Ignored as in Hermes
 * [6] PureSignal missing?
 * [5] Ignored as in Hermes
 * [4:0] Line In Gain ignored

##### C3

Ignored as in Hermes

##### C4

 * [7:6] Ignored as in Hermes
 * [5] Attenuator enabled/disable ignored
 * [4:0] Attenuator value repurposed as 0-32dB gain

#### C0[7:1] Remaining

Ignored as in Hermes













