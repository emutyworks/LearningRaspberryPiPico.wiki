* [Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack)  
A vibrant 1.14" IPS LCD screen for your Raspberry Pi Pico, with four useful buttons and a RGB LED!

## Libraries
||Doxygen|Source code|
|---|---|---|
|pimoroni-pico/libraries/pico_graphics|[Link](https://emutyworks.github.io/doxygen/pimoroni-pico/)|[Link](https://github.com/pimoroni/pimoroni-pico/tree/main/libraries/pico_graphics)|

* [ST7789VW Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/082/882/original/ST7789VW_SPEC_V1.0.pdf)
```
-[pimoroni-pico\drivers\st7789\st7789.cpp]
  void ST7789::update(bool dont_block) {
    command(reg::RAMWR, width * height * sizeof(uint16_t), (const char*)frame_buffer);

-[ViewPngImage/demo.cpp]
void pixel(int x, int y, uint16_t c) {
  pico_display.frame_buffer[x + y * 240] = c;
}
```


## Programming
* Download this file.  
https://github.com/emutyworks/LearningRaspberryPiPico/tree/main/ViewPngImage  
[demo.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/demo.cpp)  
[image_data.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/image_data.cpp)  
[png_conv.php](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/png_conv.php)  
[240x135.png](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/240x135.png)  
[display.uf2](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ViewPngImage/display.uf2)  

1. Read "240x135.png" with "png_conv.php" and export the data.
2. Write the data created in "1." to "image_data.cpp".
3. Get [pimoroni/pimoroni-pico](https://github.com/pimoroni/pimoroni-pico).
4. Copy "demo.cpp" and "image_data.cpp" to "pimoroni-pico/examples/pico_display".
5. cmake/make
6. Copy the created "display.uf2" to Raspberry Pi Pico.

* Result  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/LearningRaspberryPiPico/view_png_image.jpg" width="320">  

* Image drawing sample  

<a href="https://twitter.com/emutyworks/status/1468657232711942146"><img src="https://pbs.twimg.com/media/FGG3rw1VEAIFJwy?format=jpg&name=small" width="320"></a> 

