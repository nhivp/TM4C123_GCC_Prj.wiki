Hi, 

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

## Using the Visual Studio Code for debugging

* Download the vscode at the [link](https://code.visualstudio.com/).
* Install an extension: Cortex Debug. 

   Debugging support for ARM Cortex-M Microcontrollers with the OpenOCD GDB Server.

* Configuring the _Launch_ for debugging
   + Refer to [here](https://go.microsoft.com/fwlink/?linkid=830387) for more info.
   + Below are my configuration as an example for Tiva-C Debugging

```json
"configurations": [
        {
            "cwd": "${workspaceRoot}",
            "executable": "./demo/bare_metal_gcc/blinky_prj/blinky.axf",
            "name": "Debug Microcontroller",
            "request": "launch",
            "type": "cortex-debug",
            "servertype": "openocd",
            "configFiles": [
                "/usr/share/openocd/scripts/board/ek-tm4c123gxl.cfg"
            ]
        }
]
```

## Create a hello-world program

The source code is implemented in the repo [./wiki/preparing_environment](https://github.com/nhivp/TM4C123_GCC_Prj/tree/master/wiki/prepare_environment)

* Compiling the hello program:

```shell
cd wiki/preparing_environment
make build
```

* Flashing the program (binary files) to the Tiva-C board.

```shell

sudo lm4flash hello.axf
```

* Debugging

  **_TBD_**: Add an image for debugging on vscode

# Reference

* [Flash tool](https://github.com/utzig/lm4tools)
* [ARM Embedded Compiler](https://launchpad.net/gcc-arm-embedded)
* [On-Chip-Debugger (OpenOCD)](http://openocd.org/)
* [Build configuration on vscode](https://code.visualstudio.com/docs/editor/debugging)
* [Launch configuration for Cortex Debug](https://marcelball.ca/projects/cortex-debug/cortex-debug-launch-configurations/)
* [Getting Started with the TI Stellaris LaunchPad on Linux](https://www.jann.cc/2012/12/11/getting_started_with_the_ti_stellaris_launchpad_on_linux.html)
* [Writing udev rules](https://stackoverflow.com/questions/14174601/sample-udev-file-for-stellaris-launchpad) or [more details](http://www.reactivated.net/writing_udev_rules.html#ownership)

## Some repo on github

* [https://github.com/uctools/tiva-template](https://github.com/uctools/tiva-template)
