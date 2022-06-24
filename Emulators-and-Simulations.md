# The REN14500 Emulator

This emulator was built by the very talented Ren14500. Once the UE14500 CPU was complete, Ren got the idea to recreate the look of it in a terminal application. This was just going to entail the layout of the tubes (to some poor fidelity) and especially the VFDs and remote. The emulator was written in period-appropriate style, using the [C programming language](https://en.wikipedia.org/wiki/The_C_Programming_Language) and the [curses library](https://en.wikipedia.org/wiki/Curses_(programming_library)) for terminal I/O. Curses was around in the 80's, and has support for the ADDS terminals, which opens the possibility for the emulator to run on the Centurion some day. 

![](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/Screenshot1.png)

# Installation
[Download the Source Code and Files by Clicking this Link](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/ue14500.zip)

**Windows** (This is just one method, there are many different ways to install)

1. Install MSYS2 first (https://www.msys2.org) - follow steps 1 through 7 on that page.
2. Open MSYS2 and install curses using this command: `pacman -S mingw-w64-x86_64-pdcurses`
3. Change to the directory where UE14500.C is saved, for example: `cd /c/Users/usagi/Downloads`
4. Compile the source code using this command: `gcc -o ue14500 ue14500.c -lpdcurses`
5. Run the emulator using this command: `./ue14500.exe`

# Emulator Usage
The first thing to do is to initialize the emulator with a random (or preset) value. This can be done by by using enter or the up arrow to initialize on, and space or the down arrow to initialize off.

The emulator is now ready for use. You can use the left/right arrows, h/l keys, tab of F1-F6 to move the cursor on the remote control. To toggle a switch or the clock, you can use the up/down arrows, space or enter. 

The currently selected OpCode will be displayed in the Status Window.

# Assembler

 









