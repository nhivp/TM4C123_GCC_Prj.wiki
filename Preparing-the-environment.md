# Preparing the environment

I'm working currently with Ubuntu 16.04 (Linux), due to that's free for all.
Below are some tools and the way to creating a compiling environment on Linux.

## Flash tool

* Tools: lm4flash

  This is a command-line flash tool and able to work on all Linux, Windows and Mac OS X.
* Source: https://github.com/utzig/lm4tools
* How-to build:
   + Pre-condition: The _libusb-1.0_ must be install in advance.
   + Clone the repo: `git clone https://github.com/utzig/lm4tools.git`
   + Change directory: `cd  lm4tools/lm4flash`
   + Build: `make release PREFIX=/path/to/install`
   + Finish, add the lm4flash tool to $PATH if necessary: `export PATH=$PATH:/path/to/install`

## Compiler on Linux

* GNU ARM Embedded Toolchain
* Download: [link](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
* Extract to somewhere, and add the compiler to the $PATH as follows:

    `export PATH=$PATH:$HOME/tools/gcc-arm-none-eabi-7-2017-q4-major/bin`

## Debugger

* OpenOCD (Open On-Chip-Debugger) with ICDI support.
* Clone OpenOCD prj from GIT: `git clone git://git.code.sf.net/p/openocd/code openocd`
* Or download: [link](https://sourceforge.net/projects/openocd/files/openocd/0.10.0/)
* Need to enable ICDI support (--enable-ti-icdi) when configuring OpenOCD. To build OpenOCD, use the following sequence of commands:

```shell
cd openocd
./bootstrap
./configure --prefix=/usr --enable-maintainer-mode --enable-stlink --enable-ti-icdi
make
sudo make install
```

## Create a hello-world program

# Reference

| No. | Items                         | Links                                               | Remarks |
|-----|-------------------------------|-----------------------------------------------------|---------|
| 1   | Flash tool                    | https://github.com/utzig/lm4tools                   |         |
| 2   | ARM Embedded Compiler         | https://launchpad.net/gcc-arm-embedded              |         |
| 3   | On-Chip-Debugger (OpenOCD)    |                                                     |         |
| 4   | Build configuration on vscode | https://code.visualstudio.com/docs/editor/debugging |         |
| 5   |                               |                                                     |         |