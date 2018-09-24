## What is makefile and its purposes?

If you have no idea about what it is, please read [my article about makefile](https://www.embarcados.com.br/introducao-ao-makefile/). It is written in Portuguese language, but there is an automatic translation to English and Spanish languages.  

## Libraries & Symbols

Some libraries needs some **symbols** in compilation time to define some aspects.

In the library **pin_map.h**, for example, it is defined pins for both _TM4C123_ and _TM4C129_ boards. So in our case we need to define **PART_TM4C123GH6PM** symbol to indicate that we are using TM4C123 board.

If you use the header file **rom.h** it is needed to use **TARGET_IS_TM4C123_RB1** or similar symbol. Read secction A.3 of [Tiva TM4C123 datasheet](http://www.ti.com/lit/ds/symlink/tm4c123gh6pm.pdf) or [this thread](https://e2e.ti.com/support/microcontrollers/tiva_arm/f/908/t/541953) to check out your revision board

If you want to use CMSIS library for ARM Cortex, it’s needed to use **ARM_MATH_CM4** symbol. Please read [this tutorial at MCUon Eclipse](https://mcuoneclipse.com/2013/02/14/tutorial-using-the-arm-cmsis-library/) about how to use it.

## Compiling optimization and its consequences

When compiling, it is possible to define the level of compilation. In short words, when you use **-O3** symbol, it will generate a fast processing program but quite big binary. On the other hand, if you use **-O0** symbol, it will generate a smaller binary but not so fast at processing.

Another consequence about compilation is debugging. It is recommended to use **-O0** or **-O1** flag if you intend to use JTAG debugging afterwards. In another words, putting **-O3** in compiling won't work properly with GDB debugger.

## Where to find another flags to compiler and linker

Flags like **-mthumb -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard -ffunction-sections -fdata-sections** are indicated at **makefile** or **makedefs** files that comes together in Tiva Ware Libraries.

For more compiler options, check the [GCC site](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html#Option-Summary).

## About libraries

* Linker flags

On Linker flags writeen in makefile, _--static_ is for linking objects when compiling (other option is dynamic link, when linking occur in execution time), _--gc-sections_ is to avoid unused functions on linking and _-T ../def/project.ld_ is to reference linker options to project.ld file.

* C standard libraries

Some folks want to use functions like _printf()_ in embedded systems. One solution is to use [Newlib library](https://sourceware.org/newlib/), but there are many considerations to use it. Access the link bellow to understand its use and consequences.

[Linker error on a C project using eclipse – Stack Overflow](https://stackoverflow.com/questions/13235748/linker-error-on-a-c-project-using-eclipse)

[Getting NewLib and printf to work with the STM32 and Code Sourcery Lite eabi
](https://sites.google.com/site/stm32discovery/open-source-development-with-the-stm32-discovery/getting-newlib-to-work-with-stm32-and-code-sourcery-lite-eabi) (P.S: Code sourcery is not supported anymore.)

[C Standard Library Reference Tutorial – tutorialspoint](https://www.tutorialspoint.com/c_standard_library/)

* Linking drivers and libraries

In makefile it is seem _-ldriver_ and _-lc_ flags, another option is to directly reference to the archive in path, like _**-L**/path/to/your/location/libdriver.a_.

## About flasher and flashing 

Softwares made in IDEs commonly produce an executable file. But in our case of Bare Metal System, where there is no Operating System, it’s needed to put our binary files into them. So, it’s necessary to set the Flash Program, responsible to upload these binaries.

* The XML file

The _.ccxml_ archive found in _def_ folder is an Target Configuration file written in XML to pair the binary to the platform to be embedded. Unfortunately the easiest way to obtain it is through CCS IDE. So, it is possible to do reverse engieering to get only that file on CCS. More information about target configuration is available [here](http://processors.wiki.ti.com/index.php/Target_Configuration_-_Custom_Configurations).

If in flashing process you get the message _Cannot read 0x400FE000: data is not present_, you set wrong way at Target Configuration on CCS.

* Evaluating elf files

CCS has some interesting tools to evaluate generated files. One of them is **armofd**. You can go to the _~/ti/ccsv7/tools/compiler/ti-cgt-arm_16.9.4.LTS/bin_ folder and type **_armofd -g file.elf_** to see elf file characteristics.

* Uniflash Guides

LMFlash is for Windows, the Linux version of TM4C flasher is _Uniflash_.

[UniFlash v3 Quick Start Guide](http://processors.wiki.ti.com/index.php/UniFlash_v3_Quick_Start_Guide)