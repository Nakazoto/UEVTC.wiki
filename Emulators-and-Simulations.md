# The REN14500 Emulator

This emulator was built by the very talented Ren14500. Once the UE14500 CPU was complete, Ren got the idea to recreate the look of it in a terminal application. This was just going to entail the layout of the tubes (to some poor fidelity) and especially the VFDs and remote. The emulator was written in period-appropriate style, using the [C programming language](https://en.wikipedia.org/wiki/The_C_Programming_Language) and the [curses library](https://en.wikipedia.org/wiki/Curses_(programming_library)) for terminal I/O. Curses was around in the 80's, and has support for the ADDS terminals, which opens the possibility for the emulator to run on the Centurion some day. 

![](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/Images/Screenshot1.png)

# Installation
[Download the Source Code and Files by Clicking this Link](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/ue14500.zip)

**Windows** (This is just one method, there are many different ways to install)

1. Install MSYS2 first (https://www.msys2.org) - follow steps 1 through 7 on that page.
2. Open MSYS2 and install curses using this command: `pacman -S mingw-w64-x86_64-pdcurses`
3. Change to the directory where UE14500-EMU.C is saved, for example: `cd /c/Users/usagi/Downloads`
4. Compile the source code using this command: `gcc -o ue14500-emu ue14500-emu.c -lpdcurses`
5. Run the emulator using this command: `./ue14500-emu.exe`

# Emulator Usage
The first thing to do is to initialize the emulator with a random (or preset) value. This can be done by by using enter or the up arrow to initialize on, and space or the down arrow to initialize off.

The emulator is now ready for use. You can use the left/right arrows, h/l keys, tab of F1-F6 to move the cursor on the remote control. To toggle a switch or the clock, you can use the up/down arrows, space or enter. 

The currently selected OpCode will be displayed in the Status Window.

# Assembler
The OpCodes for the assembler were used as-is, but the syntax was fleshed out with typical things such as comments, labels (unused for now), and directives. The assembler can output in two formats: "raw" for the actual hardware and "emu" for the emulator. Like the emulator, this was designed with the Centurion in mind. It is extremely simple and doesn't even allocate any memory, so it really should be usable on the Centurion some day. 

![](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/Images/HelloS.png)

# Usage
1. First, build the assembler using this command: `gcc -o ue14500-asm ue14500-asm.c`
2. Assemble the .s program into .emu using this command: `./ue14500-asm hello.s hello.emu`
3. Run the emulator using the assembled program and store output using this command: `./ue14500-emu hello.emu out.txt`
4. Assemble the .s program into .raw using this command: `./ue14500-asm -outfmt raw hello.s hello.raw`
5. View the raw output using this command: `hexdump -C hello.raw`

![](https://github.com/Nakazoto/UEVTC/blob/main/UE14500%20Emu/Images/Screenshot2.png)