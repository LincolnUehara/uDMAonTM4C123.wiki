Firstly, please check if your system is 32 or 64 bits, and so install the following programs. The location of folders is not important, only it is needed to know where they are installed.

* [GNU ARM Embedded Toolchain](https://launchpad.net/gcc-arm-embedded): There is [a tutorial](https://gnu-mcu-eclipse.github.io/toolchain/arm/install/) to install it.
* [Tiva Ware C Series](http://www.ti.com/tool/SW-TM4C)
* [Stellaris® ICDI Drivers](http://www.ti.com/tool/stellaris_icdi_drivers?keyMatch=tm4c123gxl%20driver&tisearch=Search-EN-Everything): There is [a very well explained tutorial here](http://www.ti.com/lit/ml/spmu287c/spmu287c.pdf).
* Flasher: *For Windows users ->* Texas Instruments offers [LMFlash](http://www.ti.com/tool/LMFLASHPROGRAMMER), a flasher of binary to TM4C. *For Linux users ->* You can either use [Uniflash](http://www.ti.com/tool/UNIFLASH) or [Fabio Utzig's lm4tools](https://github.com/utzig/lm4tools) to flash the binary.
* Some 32 bits instruments:
```bash
sudo apt-get update
sudo apt-get install libz1:i386 libncurses5:i386 libbz2-1.0:i386 libstdc++6:i386
```
For those that uses Windows OS:
* [MSYS](http://www.mingw.org/wiki/msys): For Windows users. It’s a set of bash instructions to run GNU/Linux tools on Windows system

To those that will use Eclipse IDE:
* [Eclipse](https://www.eclipse.org): Preferably the last one, so all the new plugins will be accepted and won’t have bug.
* Java JDK: Install or update, because Eclipse CDT is JAVA program.