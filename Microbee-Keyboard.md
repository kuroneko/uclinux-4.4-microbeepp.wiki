General notes on how the keyboard hardware works.

# Overview

The Microbee Keyboard is shared from the Z80 mainboard - it's an 8x8 matrix, however, unlike a GPIO matrix where whole rows or columns can be scanned at once, it's an addressed matrix where only a single key can be tested at a time.

The matrix select is driven off of the CRTC's MA bus bits 9:4 (3 bits forming each of the column and row), with the sense signal being returned via the CRTC's LPEN input.

# Reading techniques

See [this post on the MSPP](https://www.microbee-mspp.org.au/forum/viewtopic.php?f=6&t=2292) for some details and Z80 code for dealing with the keyboard.

When researching against the original microbee technical notes, it's necessary to use a correct copy of the Synertek SY6545E datasheet as the MOS and other clone 6545 components do not have support for the Transparent Memory Addressing feature which is typically used to manually scan the keyboard.
