### Preparation

* Download the grblHAL code \(and unpack if as a .zip file\) to somewhere, if for an Eclipse based IDE typically outside your project workspace - if for Arduino it _has to be_ somewhere outside of your sketchbook folder.

### Compile time configuration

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

__NOTE:__ Before starting, delete prior GrblHAL library installations from the Arduino IDE. Otherwise, you'll have compiling issues!  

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

3. Open the GrblHAL_xxx_Upload example.

* Select _File > Examples > GrblHAL for xxx > GrblHAL_xxx_Upload_.  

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

---
2020-01-20
