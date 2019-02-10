# Basic theory of connection

If your radio has these pins on sticker ENA/CLK/DATA you can use this library to read data send from radio.

Here is picture of pinout of radio with pin descriptions and highlighted pins which need to be used + ground of corse!

![Radio pinout](https://raw.githubusercontent.com/wiki/tomaskovacik/VAGFISReader/radio_pinouts.png)

This option on some radios need to be enabled, search internet about this, here are few pages of rosstech wiki talking about it:

[Ross-Tech wikipage about coding Audi radios 1st generation.](http://wiki.ross-tech.com/wiki/index.php/Audi_Radio_Generation_I)

So if your radio has these pins you are good to go.

## There are 2 scenarios:
 for 5V MCU 
 MCU with not 5V logic

## 5V MCU

This scenario is pretty straight forward scenario as logic lines of this protocol are 5V and mcu is 5V, so no need to any voltage adjustment, only some protection resistors can be put on input of mcu to protect it in case 12V is connected on these pins.

## MCU with not 5V logic

In this scenario logic level are different and they need to be adjusted, lowered to be exact, so [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) need to be used or [level shifter](https://en.wikipedia.org/wiki/Level_shifter) [one like this will do](https://www.aliexpress.com/item/link/32848959234.html).

### Using voltage dividers

This is straight forward if we are talking about voltage dividers, on input we put 5V line of radio, one voltage divider for each line, and output to 3V3 MCU and ground to ground. But it is not all, as we are using 3V3 MCU, internal [pull-up](https://en.wikipedia.org/wiki/Pull-up_resistor) will not work reliably so we need to introduce external one, as these need to be on 5V side (on radio side). Here is a asci representation of these:

[![schematics on easyeda](https://image.easyeda.com/histories/a78108cc70df40079b44ec928b44cdac.png)](https://easyeda.com/tomas.kovacik/vagfisreader_voltage_dividers)


In case of active level shifters, this is same, input goues to radio and output to 3V3 MCU, ground to ground and do not forget active level shifters require aditional power to be applied, high and low voltage, 
