Open the terminal (for Windows users, PowerShell or cmd), and go to the directory where the source code is located.

Type make all. Make sure if all went right.

And then type make flash.

### On Linux terminal input/output example:
```shell
$ make all
Creating Debug folder
Creating src folder inside Debug folder
 
Building file: src/startup_gcc.c
/home/userName/workspace/gcc-arm-none-eabi-6-2017-q2-update/bin/arm-none-eabi-gcc src/startup_gcc.c -c -g -O0 -DPART_TM4C123GH6PM -DTARGET_IS_TM4C123_RB1 -I/home/userName/workspace/TivaWare_C_Series-2.1.3.156 -mthumb -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard -ffunction-sections -fdata-sections -MD -std=c99 -Wall -MMD -MP -MF"Debug/src/startup_gcc.d" -MT"Debug/src/startup_gcc.o" -o Debug/src/startup_gcc.o
 
Building file: src/blinky.c
/home/userName/workspace/gcc-arm-none-eabi-6-2017-q2-update/bin/arm-none-eabi-gcc src/blinky.c -c -g -O0 -DPART_TM4C123GH6PM -DTARGET_IS_TM4C123_RB1 -I/home/userName/workspace/TivaWare_C_Series-2.1.3.156 -mthumb -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard -ffunction-sections -fdata-sections -MD -std=c99 -Wall -MMD -MP -MF"Debug/src/blinky.d" -MT"Debug/src/blinky.o" -o Debug/src/blinky.o
 
Building target: Blinky.elf
Invoking: Cross GCC Linker
/home/userName/workspace/gcc-arm-none-eabi-6-2017-q2-update/bin/arm-none-eabi-ld ./Debug/src/startup_gcc.o ./Debug/src/blinky.o -L/home/userName/workspace/TivaWare_C_Series-2.1.3.156/driverlib/gcc -ldriver --gc-sections --static -T ./def/project.ld -o Blinky.elf 
Finished building target: Blinky.elf
 
Generate binary file from elf file
/home/userName/workspace/gcc-arm-none-eabi-6-2017-q2-update/bin/arm-none-eabi-objcopy -O binary Blinky.elf Blinky.bin
 
$ make flash
Flashing into device...
Executing the following command:
> /home/userName/ti/uniflash_4.2/deskdb/content/TICloudAgent/linux/ccs_base/DebugServer/bin/DSLite flash --config=/home/userName/workspace/Blinky/def/tm4c123gh6pm.ccxml /home/userName/workspace/Blinky/Blinky.elf

$ make clean
$ 
```