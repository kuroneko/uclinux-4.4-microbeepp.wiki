This is a collection of notes from my (Chris C's) own observations and from comments made by Ewan J. Wordsworth (of Microbee Technology) on the [MSPP Forums](https://microbee-mspp.org.au/).

Note:  These could be wrong - I am still learning the quirks of the uC in use, and my interpretations of Ewan's comments and source could be entirely mistaken.

# Basic Memory Map (after bootloaded)

Address Range (hex) | Mapped to
--------------------|-------------------
000000 - 0FFFFF     | coldfire local 1MB SRAM via mini-FlexBus (controlled by flexbus 0 registers)
100000 - 1FFFFF     | FPGA (controlled by flexbus 1 registers)
100000 - 1EFFFF     | -  most of 1MB SRAM via the FPGA (slower)
1FC000 - 1FC0FF     | -  Main (Z80) board IO ports (refer to the Microbee Technical Manual 1986)
1FF000 - 1FF7FF     | -  Main (Z80) board Screen/Attr RAM
1FF800 - 1FFFFF     | -  Main (Z80) board PCG/Color RAM

## Main Board IO Ports

The following ports are known to be mapped:
* Color Port Register (0x08)
* Font ROM Register (0x0B)
* CRTC Address Register (0x0C)
* CRTC Data Register (0x0D)
* Alpha+ Register (0x1C)

# Things to find out

* Where is the mcf52259 on-die SRAM (64k) mapped and is it available for general use?
* is the FDC available via the ioport mapping?
* what are the correct waitstates for flexbus 1 - the source is only using one set for everything, with older values commented out.
