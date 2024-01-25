## Introduction
Neo6502 supports a serial interface as a back door to the machine. It is accessible whenever the machine is waiting for a keypress. It allows the direct injection of code and data into program or graphic memory and the arbitrary insertion of keys into the keyboard buffer.
## Connections
The easiest way to connect is via the UEXT port as per the Neo6502 manual, connecting the ground line to pin 2 and TXD and RXD to pins 3 and 4 (though at present the receive is not used). It currently operates at 460kbps which is pretty quick. 

If anyone has problems please let me know and we can try a reduced speed version.
***
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/UEXTPINS.jpg/220px-UEXTPINS.jpg)
***
## Software
The Python script nxmit.zip allows transmission of tokenised BASIC, arbitrary data and graphic data.

```
python nxmit.zip <port> <cmd list>
	<port> is COM1 or /dev/ttyUSB0 or similar.
	Commands supported are :
		B:<file>		loads <file> as BASIC
		G:<file>		loads <file> into Graphic Memory
		F:<file>@<hex>		Loads <file> into CPU Memory at address <hex>
		K:<text>		Push text into keyboard buffer. Use ! for return
```

A typical command would be
``` python nxmit.zip /dev/ttyUSB0 B:mycode.bas G:mygraphics.gfx K:RUN!```

Additionally it can be used as a library, which allows you to write Python scripts to do things automatically - if you unzip nxmit.zip it is one file called __main__.py, which can be renamed, or the original is in the repository.
