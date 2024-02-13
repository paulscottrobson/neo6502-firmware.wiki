There is a pre-built version for both SD Cards and USB keys in the release. It is not necessary to build the hardware, but you can if you wish.

## Required software for building the firmware, emulators, everything :

All of this software is freely available 

- Pico SDK (Remember to set PICO_SDK_PATH to point where it's installed)
- build-essential (gcc for linux binaries)
- gcc-arm-none-eabi (gcc for ARM binaries)
- 64tass (6502 assembler)
- cmake
- SDL2 development library
- python3
    - pillow
    - gitpython
    - pyserial (optional for uploading files via serial port, not needed to build)

run:

``` 
make

