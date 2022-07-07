https://www.waveshare.com/wiki/1.3inch_LCD_HAT

|  TYPE     |      PIN      |    DISC |
| --------- | :-----------: | --------: |
KEY1        |	1          | KEY1GPIO |
KEY2        |	20         |	KEY2GPIO |
KEY3        |	16         |	KEY3GPIO |
Joystick UP |	6          |	Upward direction of the Joystick
Joystick Down|	19         |	Downward direction of the Joystick
Joystick Left|	5          |	Left direction of the Joystick
Joystick Right|	26         |	Right direction of the Joystick
Joystick Press|	13         |	Press the Joystick
SCLK        |	11         |	SCLK/SPI clock line
MOSI        |	10         |	SPI data line
CS          |	8          |	Chip selection
DC          |	25         |	Data/Command control
RST         |	27         |	Reset
BL          |	24         |	Backlight
---

```bash
{

#if git is not installed, install git. 
[[ ! -f /usr/bin/git ]] && sudo apt install git -y

#if cmake is not installed, install cmake.
[[ ! -f /usr/bin/cmake ]] && sudo apt install cmake -y

#Donwload display driver source 
[[ ! -f $HOME/.local/src/fbcp-ili9341 ]] && git clone https://github.com/juj/fbcp-ili9341.git ~/.local/src/fbcp-ili9341/

[[ ! -d $HOME/.local/src/fbcp-ili9341/build ]] && mkdir $HOME/.local/src/fbcp-ili9341/build && cd $HOME/.local/src/fbcp-ili9341/build 

[[ -d $HOME/.local/src/fbcp-ili9341/build ]] && cmake -DSPI_BUS_CLOCK_DIVISOR=30 -DWAVESHARE_ST7789VW_HAT=ON -DBACKLIGHT_CONTROL=ON -DSTATISTICS=0 .. 

[[ -f $HOME/.local/src/fbcp-ili9341/build/Makefile ]] && make -j

[[ -f $HOME/.local/src/fbcp-ili9341/build/fbcp-ili9341 ]] && sudo install $HOME/.local/src/fbcp-ili9341/build/fbcp-ili9341 /usr/bin/fbcp

}
```

