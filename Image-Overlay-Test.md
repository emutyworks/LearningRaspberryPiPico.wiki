* [Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack)  
A vibrant 1.14" IPS LCD screen for your Raspberry Pi Pico, with four useful buttons and a RGB LED!  
[ST7789VW Datasheet](https://cdn-learn.adafruit.com/assets/assets/000/082/882/original/ST7789VW_SPEC_V1.0.pdf)

## Libraries
||Doxygen|Source code|
|---|---|---|
|pimoroni-pico/libraries/pico_graphics|[Link](https://emutyworks.github.io/doxygen/pimoroni-pico/)|[Link](https://github.com/pimoroni/pimoroni-pico/tree/main/libraries/pico_graphics)|

## Programming
* Download this file.  
https://github.com/emutyworks/LearningRaspberryPiPico/tree/main/ImageOverlayTest  
[demo.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/demo.cpp)  
[image_data.cpp](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/image_data.cpp)  
[ball_32x32.png](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/ball_32x32.png)  
[bg_240x135.png](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/bg_240x135.png)  
[png_conv_ball.php](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/png_conv_ball.php)  
[png_conv_bg.php](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/png_conv_bg.php)  
[display.uf2](https://raw.githubusercontent.com/emutyworks/LearningRaspberryPiPico/main/ImageOverlayTest/display.uf2)  

1. Read "bg_240x135.png" with "png_conv_bg.php" and export the data.
2. Read "ball_32x32.png" with "png_conv_ball.php" and export the data.
3. Write the data created in "1. and 2." to "image_data.cpp".
4. Get [pimoroni/pimoroni-pico](https://github.com/pimoroni/pimoroni-pico).
5. Copy "demo.cpp" and "image_data.cpp" to "pimoroni-pico/examples/pico_display".
6. cmake/make
7. Copy the created "display.uf2" to Raspberry Pi Pico.

* Result  
[![Learning Raspberry Pi Pico: Image Overlay Test](https://img.youtube.com/vi/e2MYTPTvSPU/0.jpg)](https://www.youtube.com/watch?v=e2MYTPTvSPU)