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

(formatting broken - this wiki doesn't support tables!)

|Lua|Sequence|Windows|Xterm|Description|
|ri|ESC M|✓|✓|Reverse index|
|sc|ESC 7|✓|✓|Save cursor position|
|rc|ESC 8|✓|✓|Restore cursor position|
|cpr|CSI 6n|✓|✓|Report cursor position(*)|
|cuu|CSI <n> A|✓|✓|Cursor up|
|cud|CSI <n> B|✓|✓|Cursor down|
|cuf|CSI <n> C|✓|✓|Cursor forward|
|cub|CSI <n> D|✓|✓|Cursor backward|
|cnl|CSI <n> E|✓|✓|Cursor next line|
|cpl|CSI <n> F|✓|✓|Cursor previous line|
|cha|CSI <n> G|✓|✓|Cursor horizontal absolute|
|vpa|CSI <n> d|✓|✓|Vertical position absolute (cursor)|
|cup|CSI <x>;<y> H|✓|✓|Cursor position|
|show|CSI ?25h|✓|✓|Show cursor|
|hide|CSI ?25l|✓|✓|Hide cursor|
|su|CSI <n> S|✓|✓|Move text up (scroll up)|
|sd|CSI <n> T|✓|✓|Move text down (scroll down)|
|ich|CSI <n> @|✓|✓|Insert spaces & move text right|
|dch|CSI <n> P|✓|✓|Delete characters & move text left|
|ech|CSI <n> X|✓|✓|Overwrite characters with space|
|il|CSI <n> L|✓|✓|Insert lines, shifting down|
|dl|CSI <n> M|✓|✓|Delete lines, shifting up|
|ed0|CSI 0J|✓|✓|Erase to end of display|
|ed1|CSI 1J|✓|✓|Erase to cursor from start of display|
|ed2|CSI 2J|✓|✓|Erase entire display|
|el0|CSI 0K|✓|✓|Erase to end of line|
|el1|CSI 1K|✓|✓|Erase to cursor from start of line|
|el2|CSI 2K|✓|✓|Erase entire line|
|sgr|CSI <s>m|✓|✓|Set character attributes|
|hts|ESC H|✓|✓|Horizontal tab set|
|cht|CSI <n> I|✓|✓|Horizontal tab forward|
|cbt|CSI <n> Z|✓|✓|Horizontal tab backward|
|tbc|CSI 0g|✓|✓|Clear tab at current column|
|tbca|CSI 3g|✓|✓|Clear all tabs|
|dec|ESC (0|✓|✓|DEC line drawing character set|
|ascii|ESC (B|✓|✓|US-ASCII character set|
|decstbm|CSI <t>;<b> r|✓|✓|Set scrolling region (top; bottom)|




