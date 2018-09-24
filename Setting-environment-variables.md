### For Windows users:

Go to **_Control Panel_** > **_System and Security_** > **_System_** > **_Advanced system settings_** > **_Advanced_** Tab > **_Environment Variables_**.

Set the following variables:
```
GCC_HOME as C:\path\to\your\GNU\ARM\Embedded\Toolchain
TIVA_LIB as C:\path\to\your\TivaWare_C_Series-X.X.X.XXX
TIVA_FLASH as C:\path\to\your\LM4Flash
```
There is no need to set JAVA_HOME environment variable on Windows OS to use Eclipde IDE. [Check this 2013's Stack Overflow discussion](http://stackoverflow.com/questions/18487814/how-does-eclipse-find-the-jre-or-jdk-locaton).

### For Linux users:

Open the terminal and edit **_/etc/bash.bashrc_**

```bash
# Setting environment variables
export GCC_HOME=/path/to/your/GNU/ARM/Embedded/Toolchain
export TIVA_LIB=/path/to/your/TivaWare_C_Series-X.X.X.XXX
export TIVA_FLASH=/path/to/your/uniflash
export JAVA_HOME=/path/to/your/java_jdk  # For Eclipse IDE