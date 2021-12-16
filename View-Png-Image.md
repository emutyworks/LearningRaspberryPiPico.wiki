* [Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack)  
A vibrant 1.14" IPS LCD screen for your Raspberry Pi Pico, with four useful buttons and a RGB LED!  
[ST7789VW Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/082/882/original/ST7789VW_SPEC_V1.0.pdf)

## Libraries
||Doxygen|Source code|
|---|---|---|
|pimoroni-pico/libraries/pico_graphics|[Link](https://emutyworks.github.io/doxygen/pimoroni-pico/)|[Link](https://github.com/pimoroni/pimoroni-pico/tree/main/libraries/pico_graphics)|

## Tools
* [Converter to PNG](http://emutyworks.com/pico/conv_png.php)  
Converter to create 16-bit color data from PNG images.  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/LearningRaspberryPiPico/tools_converter_to_png.png" width=""><br>
*[Structure of color data](https://github.com/emutyworks/LearningRaspberryPiPico/wiki/View-Png-Image#structure-of-color-data)

## Programming
* Download this file.  
https://github.com/emutyworks/LearningRaspberryPiPico/tree/main/ViewPngImage  
[demo.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/demo.cpp)  
[image_data.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/image_data.cpp)  
[240x135.png](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/240x135.png)  
[display.uf2](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/display.uf2)  

1. Convert "240x135.png" to 16-bit color data with [conversion tool](http://emutyworks.com/pico/conv_png.php).
2. Write the data created in "1." to "image_data.cpp".
3. Get [pimoroni/pimoroni-pico](https://github.com/pimoroni/pimoroni-pico).
4. Copy "demo.cpp" and "image_data.cpp" to "pimoroni-pico/examples/pico_display".
5. cmake/make
6. Copy the created "display.uf2" to Raspberry Pi Pico.

* Result  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/LearningRaspberryPiPico/view_png_image.jpg" width="320">  

* Image drawing sample  

<a href="https://twitter.com/emutyworks/status/1468657232711942146"><img src="https://pbs.twimg.com/media/FGG3rw1VEAIFJwy?format=jpg&name=small" width="320"></a> 

## Structure of color data
```
[libraries/pico_graphics/pico_graphics.hpp]
    constexpr Pen create_pen(uint8_t r, uint8_t g, uint8_t b) {
      uint16_t p = ((r & 0b11111000) << 8) |
                  ((g & 0b11111100) << 3) |
                  ((b & 0b11111000) >> 3);

      return __builtin_bswap16(p);

--------------------------------------------------------------
- Bit order
ggbbbbbrrrrrggg

- Result of "__builtin_bswap16(p)"
r=0,g=0,b=249(0b11111001)
0b0001111100000000(7936)

r=0,g=249(0b11111001),b=0
0b1100000000000111(49159)
r=0,g=233(0b11101001),b=0
0b0100000000000111(16391)
r=0,g=241(0b11110001),b=0
0b1000000000000111(32775)
r=0,g=113(0b01110001),b=0
0b1000000000000011(32771)
r=0,g=49 (0b00110001),b=0
0b1000000000000001(32769)
r=0,g=17 (0b00010001),b=0
0b1000000000000000(32768)
r=0,g=129(0b10000001),b=0
0b0000000000000100(4)
r=0,g=161(0b10100001),b=0
0b0000000000000101(5)
r=0,g=169(0b10101001),b=0
0b0100000000000101(16389)
r=0,g=177(0b10110001),b=0
0b1000000000000101(32773)

r=249(0b11111001),g=0,b=0
0b0000000011111000(248)

--------------------------------------------------------------
- php sample code
$r = 249;
$g = 249;
$b = 249;

$r = ($r & 0b11111000);
$b = ($b & 0b11111000) << 5;
$g1 = ($g & 0b00011000) << 11;
$g2 = ($g & 0b11100000) >> 5;
$g = $g1 | $g2;

$rgb = $r | $g | $b;
echo "$rgb\n";
printf("%b",$rgb);
```
