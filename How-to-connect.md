# Basic theory of connection

Radio pins ENA/CLK/DATA are connected to MCU, also ground must be common.

Here is picture of pinout of radio with pin descriptions and highlighted pins which need to be used + ground of corse!

![Radio pinout](https://raw.githubusercontent.com/wiki/tomaskovacik/VAGFISReader/radio_pinouts.png)

This option on some radios need to be enabled, search internet about this.


We are talking about this pins on radio (check sticker on yours, 




## There are 2 scenarios:
 for 5V MCU 
 for any other voltage MCU

## case of 5V MCU

This scenario is pretty  straight forward scenario as logic lines of this protocol are 5V and mcu is 5V, so no need to voltage any voltage adjustment, only some protection resistors can be put on input of mcu to protect it in case 12V is connected on these pins.


