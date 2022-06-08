# Welcome to the luawincon wiki!

The luawincon API is a thin wrapper over the core Microsoft [Windows API](https://docs.microsoft.com/en-us/windows/console/).
An important document to read is the [ecosystem roadmap](https://docs.microsoft.com/en-us/windows/console/ecosystem-roadmap).
The core Win32 console functionality is moving towards the Unix model, with _virtual terminal sequences_ (high level console I/O)
being used to control the display formatting, rather than explicit function calls (low level console I/O).
However, it is still necessary to use some of the low level console I/O functions to enable the high level interface, and
to detect window resize events.

Eventually, my intention is for the luawincon code to publish two Lua modules:
1. wincon (C code; interfacing to the Win32 console API)
2. winvt (Lua code; using wincon to enable virtual terminal sequences)

## Virtual terminal sequences

The virtual terminal sequences supported by Windows are documented [here](https://docs.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences). There is also extensive documentation about the Digital terminals [here](https://vt100.net/) and the control sequences supported
by [xterm](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html).





