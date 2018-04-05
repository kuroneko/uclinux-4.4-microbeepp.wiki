# Prerequisites

In order to build uCLinux you will need:

* A modern amd64/x64 Linux System or suitable substitute (see below)
* A m68k-uclinux toolchain that uses gcc 5.4
* A bit of patience and a lot of disk space.

## Suitable Systems

The current uCLinux toolchain has only been packaged for Linux.  It can be built from source, but the build script is a bit unreliable.

A binary toolchain is available that is known to work on Ubuntu 16.04 LTS on amd64 machines.  This means it also works with the Ubuntu distribution available under the Windows Subsystem for Linux (WSL) available for Windows 10.

It may work with other Linux distributions on amd64.  It will not work on 32bit ia32 systems - those will need to build the toolchain from source.

It should also work on MacOS X systems if built from source.

## Getting the toolchain

There are two options:  Installing the binary toolchain as provided, or building it from source.

### Installing the Binary Toolchain

From either the [uCLinux website](http://www.uclinux.org/pub/uClinux/m68k-elf-tools/) or from it's [mirror on SourceForge](https://sourceforge.net/projects/uclinux/files/), download the "m68k binaries" for the 20160822 toolchain.  The filename should be `m68k-uclinux-tools-20160822.tar.bz2`.

Note: despite being labelled as m68k binaries, they are, in fact, amd64 binaries to target m68k

Having downloaded the binary release, decompress the archive from your root directory.  This will most likely need to be done as root as it writes into the `/usr/local` trees.

e.g:
```
cd / && sudo tar jxvf path/to/m68k-uclinux-tools-20160822.tar.bz2
```

### Building the Toolchain from source.

Make sure you have a full toolchain for your platform (install `build-essential` on Ubuntu/Debian) and you also have the xz decompressor (package `xz-utils` on Ubuntu/Debian).

From either the [uCLinux website](http://www.uclinux.org/pub/uClinux/m68k-elf-tools/) or from it's [mirror on SourceForge](https://sourceforge.net/projects/uclinux/files/), download the following files:
* `binutils-2.25.1.tar.bz2`
* `build-uclinux-tools.sh`
* `elf2flt-20160818.tar.gz`
* `gcc-5.4.0-fix-libgcc-build.patch`
* `gcc-5.4.0.tar.bz2`
* `linux-4.4.tar.gz`
* `uClibc-0.9.33.2-m68k.config`
* `uClibc-0.9.33.2.tar.xz`

Place all these files in a single (build) directory.

Note:  the shipping `build-uclinux-tools.sh` script is broken in a handful of ways - it isn't possible to build the toolchain for a different prefix yet, and the shipping script assumes you're willing to compile as root - this is generally not a good idea, but unfortunately, necessary unless you feel like fixing the build script.

Fix the permissions, and invoke the build script as root.
```
chmod a+x build-uclinux-tools.sh
sudo ./build-uclinux-tools.sh build
```

This will install the bits of the toolchain into `/usr/local` as it goes.

If it errors out, fix the problem (based on the errors), and continue the build from the start of the most recent stage using `sudo ./build-uclinux-tools.sh continue`

## Prepare and build the uclinux-dist tree

Check out this repo, and follow the instructions in README.

When selecting vendor and machine type, choose "MicrobeeTechnology" and "MicrobeePremiumPlus".  

This will pick the current known good settings for the kernel and userspace.  You can then use the customisation options to vary what actually gets built.
