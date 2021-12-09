Learning Raspberry Pi Pico programming step by step.

|Libraries|Doxygen|Source code|
|---|---|---|
|pimoroni-pico/libraries/pico_graphics|[Link](https://emutyworks.github.io/doxygen/pimoroni-pico/)|[Link](https://github.com/pimoroni/pimoroni-pico/tree/main/libraries/pico_graphics)|

## Resources
* [Raspberry Pi Pico SDK Documentation](https://raspberrypi.github.io/pico-sdk-doxygen/index.html)
* [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
* [pico-bootrom](https://github.com/raspberrypi/pico-bootrom)

## Books
* [RP2040 Assembly Language Programming: ARM Cortex-M0+ on the Raspberry Pi Pico](https://www.amazon.com/dp/B09KKL8VXQ/) | [Sample Code](https://github.com/Apress/RP2040-Assembly-Language-Programming)

# Software Development (C/C++)
* [How to blink an LED with Raspberry Pi Pico in C](https://www.raspberrypi.com/news/how-to-blink-an-led-with-raspberry-pi-pico-in-c/)
* [The C/C++ SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)

## SDK Setup
```
*I built on Ubuntu on WSL2
$ mkdir pico
$ cd pico
$ export SKIP_VSCODE=1
$ export SKIP_UART=1
$ sudo apt update
$ wget -O pico_setup.sh https://rptl.io/pico-setup-script
$ chmod +x pico_setup.sh
$ ./pico_setup.sh

- "CMake Error at examples/breakout_bme688/bme688_parallel.cmake:3"
https://github.com/pimoroni/pimoroni-pico/issues/189
$ git submodule update --init
```