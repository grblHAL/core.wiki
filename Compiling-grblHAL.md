## Web Builder (new, work in progress)

Some drivers can now be built using the [Web Builder](http://svn.io-engineering.com:8080/).

This has a user interface where driver features can be selected and the generated firmware can be downloaded from.

How to flash the firmware is dependent on the driver and the board, some supports flashing via a SD card, some via a dedicated programmer and some via USB.
I plan to add documentation for how to flash along the downloaded firmware in a zip file.

Here is an overview:

* ESP32: Either [Flash Download Tool](https://www.espressif.com/en/support/download/other-tools) \(Windows only - [how to use](https://domoticx.com/esp32-software-esp-flash-download-tool-flasher/)\) or [python utility](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/esptool/flashing-firmware.html).

* iMXRT1062 \(Teensy 4.x\): Use the [Teensy Loader App](https://www.pjrc.com/teensy/loader.html).
From build 20250514 `$BL` can be used to put the controller in bootloader mode, useful when access to the programming button is restricted.

* STM32Fxxx: Use a debug probe such as [ST-Link](https://www.st.com/en/development-tools/st-link-v2.html), upload via virtual drive \(Nucleo boards\), SD card or USB depending on the board.

* SAM3X8E \(Due\): [Bossa flash programming utility](http://www.shumatech.com/web/products/bossa). [How to use](https://mdac.com.au/2018/01/14/programming-the-arduino-due-with-bossa/) the utility.

* RP2040 \(Pi Pico & Pi Pico W\): Press and hold _BOOTSEL_ while plugging in the USB cable. This will mount a virtual drive, just drop the image \(_firmware.uf2_\) on it to flash.

## Preparation

#### Which build environment is used for building

The default build environment is listed in the last row of the [driver lists](https://github.com/grblHAL/drivers).

### Getting the source code

* Download the grblHAL driver for the processor of choice \(and unpack if as a .zip file\) to somewhere, if for an Eclipse based IDE typically outside your project workspace - if for Arduino it _has to be_ somewhere outside of your sketchbook folder.  
The best way to download is to use [git](https://git-scm.com/downloads) or [Github desktop](https://desktop.github.com/) as this will automatically fetch the required submodules.

The repository URL or _Download ZIP_ button will appear when clicking on the green _Code_ button in the driver repository page.

![Download](images/download.png)

An example for the iMXRT1062 driver \(for Teensy 4.x boards\):

#### Using [git](https://git-scm.com/downloads) command line

Open a command window/console and `cd` to the directory to download to then for the initial download issue:

`git clone --recurse-submodules https://github.com/grblHAL/iMXRT1062.git`

This will create a directory for the driver and fetch the driver and all required and optional submodules.

For later updates `cd` to the driver directory and issue:

`git pull --recurse-submodules`

#### Using [Github desktop](https://desktop.github.com/) \(Windows and MacOS\)


Select _File > Clone repository..._ and then the _URL_ tab, paste or type the URL in the _Repository URL_ field and select the directory \(_Local path_\) to download to if somewhere else that the default suggested.
Then press _Clone_ to download.

AFAIKT Github desktop does not fetch the latest submodules when fetching updates so either command line git has to be used or the local copy has to be deleted and then cloned anew.

#### Using [Tortoise git](https://tortoisegit.org/) \(Windows only\)

I have not installed this yet but should be possible to use.

#### Downloading zip

The zip-file downloaded for a driver sadly does not contain the submodule code, only empty folders for it, so this has to be downloaded separately and copied to the correct ones.
As a bare minimum the [core](https://github.com/grblHAL/core) has to downloaded and copied to the _grbl_ folder, other submodules are dependent on the configuration in _`my_machine.h`_.

Some drivers "hide" the linked submodules down in the source tree - for the iMXRT1062 driver they can be seen, and opened from, the [grblHAL_Teensy4/src](https://github.com/grblHAL/iMXRT1062/tree/master/grblHAL_Teensy4/src) folder, for most they are visible from the root.
Submodules are shown as a link \(typically in a blue color\) and has a `@` character followed by an id after the folder name.  
__NOTE:__ It is best to follow submodule links provided in the driver for download as this may lead to code that could be different from the one downloaded directly from the core or a plugin repository. If different compile or run time errors are likely to surface.

## Compile time configuration

Note that changing the configuration files after a driver is loaded into the IDE must be done by editing the files in their new location.

For Eclipse based IDEs this can be done by opening the files from the _Project Explorer_ and edit them in the in-built editor.  
For the Arduino IDEs this is a bit more involved as the files cannot be seen from the in-built editor. See below for where they can be found. 

Files involved are:

* _`my_machine.h`_ - for driver specific options such as which board to compile for and for enabling driver features. Note that a few drivers do not have this file available.
* _`grbl/config.h`_ - for options common to all drivers.

These two are normally the files most end users need to modify, at least _`my_machine.h`_ should be checked and possibly changed for which board map to use as a minimum.

* _`*_map.h`_ - files for board pin assignments etc. 

These files should normally not be changed by end users, it is recommended to to create a new one instead should the need arise.

* _`driver.h`_ - used for driver specific options, handles the selected options in _`my_machine.h`_ or from compiler command line options.
* _`grbl/grbl.h`_ - used for basic settings. Changing settings in this file may break senders.
* _`grbl/defaults.h`_ - for default values for the `$<n>` settable options. Do not change these unless adding new settings. Override in _`grbl/config.h`_ instead or use `$<n>` commands at run time to set values.

These files should normally not be changed by end users.

### Arduino IDE

__NOTE:__ Before starting, delete prior grblHAL library installations from the Arduino IDE. Otherwise, you'll have compiling issues!  

On a Mac, Arduino libraries are located in _`~/My Documents/Arduino/libraries/`_.  
On Windows, it's in _`My Documents\Arduino\libraries`_.  
On Linux (Ubuntu), it's in _`/usr/share/arduino/libraries`_

In the examples below replace _xxx_ with the driver name you want to compile for.  

1. Launch the Arduino IDE

* Make sure you are using the most recent version of the Arduino IDE!

2. Load the selected _`grblHAL_xxx`_ folder into the Arduino IDE as a Library.

* Select the _Sketch > Include Library > Add .ZIP Library_ menu. _Add .ZIP Library_ supports both a .ZIP file or a folder. In our case, there is no .ZIP file.

You can confirm that the library has been added by checking the _File > Examples_ menu, scroll to the bottom of the list where you should see _grblHAL for xxx_.  
__IMPORTANT:__ Select the _`grblHAL_xxx`_ folder inside the driver folder, which only contains the source files and an example directory.
If you accidentally select the .zip file or the wrong folder, you will need to navigate to your Arduino library, delete the mistake, and re-do Step 2.

3. Open the grblHAL_xxx_Upload example.

* Select _File > Examples > grblHAL for xxx > grblHAL_xxx_Upload_.  

4. Compile and upload Grbl to your Arduino.

* Connect your board to your computer.
Make sure your board is set to the correct one in the _Tools > Board: xxx_ menu and the port is selected correctly by _Tools > Port_.

Select the _Skecth > Upload_ menu, and grblHAL should compile and flash to your board!

### Eclipse based IDE

The STM32F4xx driver is used in the example below, substitute this with your choice of driver. Note that there may be slight differences between the different IDEs in how this is done.

* In the STM32CubeIDE select _File > Import > General > Existing projects into workspace_.
* Select your _`drivers/STM32F4xx`_ folder for _Select root directory_.
* Check _Copy projects into workspace_ if you want it added to your current workspace. It is recommended that you do so.
* Click _Finish_.
* Right click the project and select _Build project_ to build.

How to flash will vary for the different IDEs and also for what kind of board. Some will require an external debug probe, some has an on board debug probe and some even allow copying the binary file to a flash drive that the board may present.

Compile time configuration can be done from the IDE by adding symbols via the UI. An example for the STM32CubeIDE:

We want to use the CNC3040 board map for a four axis machine with native serial over USB communication.  
To set this up right click on the project root in _Project Explorer_ and select _Properties > C/C++ General > Paths and Symbols > Symbols_.

Add `OVERRIDE_MY_MACHINE`, this will disable any options selected in _my_machine.h_.  
Add `BOARD_CNC3040`, this to select the board pin mappings file.  
Add `N_AXIS` and set the value to `4`.  
Add `USB_ENABLE` and set the value to `1`.  

_Apply and Close_ and then rebuild - there is no need to change source files if this option is used. :-)

__Note:__ All options in _grbl/config.h_ can also be set like this.  
__Note:__ Do _not_ change or delete existing symbols unless told so in the driver ReadMe.

![STM32 Symbols](images/STM32_Symbols.png)

### Visual Studio Code \(VSCode\)

The default build environment for Pi Pico \(RP2040\) is VSCode, see the [driver readme](https://github.com/grblHAL/RP2040) for link to information on how to.  
Other drivers may also be built using VSCode, but this is not supported by the project for the time beeing.

### PlatformIO

Some drivers come with a _platformio.ini_ file that may be used for building.

__NOTE:__ These are community provided, I do _not_ keep these updated since I do not use PlatformIO
for building during development. If there are issues with them please fix and submit a PR with the changes!

__NOTE:__ The Web Builder do use PlatformIO for building most of the drivers, the generated .ini-file \(job.ini\) can be added
to the output by using [this link](https://svn.io-engineering.com:8443/?dev=1) when building.
This can then be modified as needed and used for local builds.

---
2025-09-19
