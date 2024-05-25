Welcome to the Neo6502 wiki. Useful places you may want to go

* [[Getting Started]]
* [[Emulator usage]]
* [[Cross Development]]
* [[Building Firmware]]
* [[Building the Emulator]]
* [[Autostarting programs]]
* [[Serial Interface]]
* [[Mos Interface]]
* [[Keyboard Locales]]
* [[Using LLVM for MOS]]
* [[Mad‐Pascal-for-Neo6502]]
* [Neo 6502 Web Page](http://www.neo6502.com)
* [Olimex Home Page](http://www.olimex.com)
* [Neo6502 product page](https://www.olimex.com/Products/Retro-Computers/Neo6502/open-source-hardware)
* [Adding extra I/O ports](https://www.makerhacks.com/mcp23017/)
* [[Software links]]

***

![](https://github.com/OLIMEX/Neo6502/blob/main/DOCUMENTS/Neo6502-1.jpg)

***

### My Development Environment

People sometimes ask about this, so here it is.

* Arch Linux
* Sublime Text is the editor  
* The usual Linux build programs
* ARM GCC v13.2
* Python 3.11.6 with PySerial PIL/Pillow installed (does the graphics conversion stuff).  
* 64tass
* CMake 3.28.1 

Hardware is a i5-4690 with 16Gb of RAM, most of the uploading uses a Pico based debugger from  "The Pi Hut" which I think is a standard design. A Raspi Keyboard with USB hub, a SanDisk USB3.1 key and Olimex's SDCard device are permanently plugged in. You can't use both at once but they don't seem to upset each other.
