There is a very well explained [tutorial to install OpenOCD on Eclipse](http://gnuarmeclipse.github.io/openocd/install/).

The direct link to download OpenOCD is [here](http://openocd.org/) or [here](https://github.com/gnu-mcu-eclipse/openocd/releases)

### Quick guide

Go at _Help_ > _Install New Software_.

Type "**GNU ARM Eclipse - http://gnuarmeclipse.sourceforge.net/updates**" and press enter. It will connect to the site.

Click _Next_ twice and on _I accept the terms of licence agreement_ and then click _finish_. Restart Eclipse IDE.

Follow the subsequent instructions written [here](http://gnuarmeclipse.github.io/debug/openocd/).

* P.S.1: Type **Config options** as "**-f board/ek-tm4c123gxl.cfg**".

* P.S.2: Check the value of executable in **GDB Client Setup**.

* P.S.3: Add "**set remotetimeout 4**" at **Command** because in some cases Tiva could delay to respond to the computer (the default time is 2 seconds, but in empiric tests was seen to be better to set 4).