
# Waveshare 3.5" HUT for Raspberry Pi

This [LCD](https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A)) is pretty common all around. It is relatively cheap and of decent quality.
However it doesn't support brightness control. Below you will find how I hacked my way to retrofit this functionality into my LCD.
Mind that this LCD internally can differ a lot between batches, model years or weather this LCD is counterfeited or not.

Before I started doing it my way I dug thru "internets" and found the following instructions that were helpful, but my LCD model was different:
- [Adding brightness control for cheap LCD](https://www.raspberrypi.org/forums/viewtopic.php?t=149887)
- [meteogrammer and his hack](https://github.com/Robotto/meteogrammer#display-hack)

The [schematic](https://www.waveshare.com/w/upload/f/fb/3.5inch-RPi-LCD-A-Schematic.pdf) of my LCD - at least it is pretty close.

So, please think twice or more before you decide to make any changes that will void your warranty (if you have one :). Make sure your
version looks the same as mine, if not check above links - maybe they will more relevant.

### Things required

- soldering iron
- sharp cutting knife
- some wires
- a multimeter might be helpful 

### Instructions

- compare the photos below with the LCD you have
- identify the traces to cut - we simply cut off 3.3V for LEDs (and for decoding circuits, but keep calm and read on)
- remove bits of blue film to have good soldering points
- you have to solder a bridge for decoding circuits as they used the same 3.3V as for LEDs  
- solder two wires as illustrated below - will use them to control (PWM) the brightness

![LCD back](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/lcd/01.jpg)
![Traces to cut](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/lcd/02.jpg)
![Traces to cut](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/lcd/03.jpg)
![Final](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/lcd/04.jpg)
![Final](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/lcd/05.jpg)

Don't close these two wires - it will supply 5V to LEDs, it won't be healthy for them. You want to test before going further either use multimeter or close it thru a resistor (you need to drop at least 1.5V @ 70-100mA so calculate its resistency).

### Prepare brightness module

- see schematic [here](wiki/Schemes)
- the list of electronic elements:
  - optocoupler, like [2N24](https://www.vishay.com/docs/83725/4n25.pdf)
  - NPN transistor, for example 2N2222
  - resistors: 10ohm, 100ohm, 220ohm
- you can use this [Prototype board for RPi Zero](https://botland.com.pl/en/raspberry-pi-hat-extenders-findings/11714-breakout-pi-zero-prototype-board-for-raspberry-pi-zero-7426787870132.html) to solder this module together.
As you can see this proto board has enough space to do that:

![Proto board for RPi](https://github.com/pskowronek/home-air-quality-and-assistant.wiki/raw/master/res/proto-board.jpg)

If you succeeded, then in the console you can run:
- ```gpio -g mode 12 pwm``` 
- ```gpio -g pwm 12 value``` (value between 0-1023)
- ```gpio pwm-ms``` - it seems thise mode of PWM is better - I think either opto or NPN is not quick enough in balanced mode (a default one).

### Auto-adjust to ambient light

To automatically dim the LCD in function of ambient light I use I2C module TSL2561 and this script all of this script: [brightness.sh](https://github.com/pskowronek/home-air-quality-and-assistant/blob/master/brightness.sh).

