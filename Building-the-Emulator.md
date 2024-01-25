# Building emulators only

## Required software
- build-essential (gcc compiler)
- python3
- Python Imaging Library / Pillow
- SDL2 development library.
- 64tass
- x86_64-w64-mingw32-g++ (if building the Windows version)

## Building
To build the emulators use either `make linux` or `make windows` ; clean is not required, this is done for you.

### Javascript version
The Javascript version requires a recent version of emscripten - the ones in the Ubuntu and Arch repositories at the time of writing (Jan 2024) do not compile it correctly ; it requires downloading emscripten from github.