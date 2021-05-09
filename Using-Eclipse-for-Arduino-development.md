It is possible to use the Eclipse editor to develop code for Arduino targeted drivers.
This is a walktrough of howto for Windows and the iMRX1062 driver for Teensy 4.x.  

The same process can be used for the Due and MKRZERO, Eclipse project folder names for these are _Driver SAM3X8E_ and _Driver SAMD21_ respectively.

Download and install [Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/).

Download and install [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html).

Clone or download and unzip the relevant [grblHAL](https://github.com/grblHAL) driver source to a folder somewhere of your choice.

Create a folder for your Eclipse workspace.

Create a folder in the Eclipse workspace folder and name it _Driver Teensy4_.

1. Drag and drop with right mouse button from the grblHAL source folder to the _Driver Teensy4_ folder just created and select _Drop here... > Symbolic link_ from the menu:

* all files in the _IMXRT1062\grblHAL_Teensy4\src_ folder. Do not drag and drop any folders!

2. Start Eclipse and select the workspace folder you created above.

* import the _Driver Teensy4_ project with _File > Open Projects from File System..._.
* right click on the newly imported _Driver Teensy4_ project and select _Properties_ from the menu then _Resource > Linked Resources_ in the Properties dialog.
* correct path variables that does not match your environment and press _Apply and Close_
* right click on the _Driver Teensy4_ project and select _Index > Rebuild_. Note that sometimes when changing the configuration it may be necessary to repeat this.

If this went well the Eclipse editor can now be used and you can enjoy syntax coloring, code not compiled in the current configuration with grey background, tooltips, autocomplete and other goodies.

3. I still use the Arduino IDE for compilation and upload, we have to trick it to use the source files from the grblHAL source like we did for Eclipse:

* open your Arduino _library_ folder, found in _My Documents > Arduino libraries_.
* copy the _IMXRT1062\grblHAL_Teensy4_ folder from the grbl sources to the _library_ folder.
* delete the contents of the _library\grblHAL_Teensy4\src_ folder.

Then drag and drop in the same way you did to the Eclipse _Driver Teensy4_ project folder:
* all files in the _IMXRT1062\grblHAL_Teensy4\src_ folder except files starting with `.`. Do not drag and drop any folders!
* the _grbl_ folder.
* all plugin folders listed in the _IMXRT1062\grblHAL_Teensy4\src_ folder from the _plugins_ folder.

4. Start the Arduino IDE and open the grblHAL library for Teensy 4 from the Arduino _Examples_ menu, select the correct board and upload. 

5. If you cloned grblHAL it is now possible to push from the grblHAL folder as all file changes is still stored there.

---
2021-05-09
