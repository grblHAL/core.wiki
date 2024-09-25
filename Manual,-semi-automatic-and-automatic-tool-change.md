### Manual, semi-automatic and automatic tool change
---

grblHAL has core support for tool change functionality via `M6`. Manual or semi-automatic tool change options are available when the driver and the sender supports the [tool change protocol](Manual-tool-change-protocol) extension. Automatic tool change (ATC) mode requires driver support and is fully transparent to the sender.

#### Tool change modes:

* __Normal or basic mode \(0\)__  
This mode is present in all versions of grblHAL and is 100% manual. Commands for stopping spindle and coolant and possibly moving to a tool change position should be added to the gcode program, as well as restoring spindle, coolant and position after the tool change is complete.

* __Manual touch off \(1\)__  
Manual touch off mode will stop the spindle and coolant and then move the linear axis to the home position for the tool change. After the tool is changed a manual or automatic touch off by the `$TPW` command has to be performed before a cycle start is issued. On receiving the cycle start command the spindle and coolant is restored and the controlled point \(tool tip\) is moved back to the original position. If manual touch off is performed typically the new offset position is entered in the sender DRO before issuing the cycle start command. If automatic touch off succeeds the cycle start command is issued automatically.

* __Manual touch off @ G59.3 \(2\)__  
This mode is similar to mode 1 above, the difference is a move to the G59.3 offsets is added after the move to the home position. This is useful when a predefined position is used for the tool touch off.

* __Automatic touch off @ G59.3 \(3\)__  
Again similar to mode 1 above, the difference is when the cycle start command is issued an automatic tool touch off is performed on the tool sensor at the G59.3 offsets.

* __Ignore \(4\)__  
Record the tool number and ignore `M6`.

* __Automatic tool change \(ATC\)__  
This mode is fully transparent to the sender and is dependent on either plugin code written in C or macro based.  
Macro based ATC implementations requires [expression and flow control](https://github.com/grblHAL/core/wiki/Expressions-and-flow-control)
and [SD card and/or littlefs](https://github.com/grblHAL/Plugin_SD_card/) enabled in the controller.


__Note:__ Mode 1 - 3 is available from build 20200805, mode 4 from build 20200929. [Setting](Additional-or-extended-settings#Manual-tool-change-settings) `$341` is used to set the mode and settings `$342` - `$344` for probing distance and feed rates. 

__Note:__ Automatic touch off mode and the `$TPW` command requires an initial tool length offset to be established before use. This can be done by manually issuing a tool change command for the first tool and then setting the offset by issuing a `$TLR` system command.

#### System commands:

`$TLR` command is a shorthand for `T`ool `L`ength `R`eference. Used to set the initial tool length reference after a sucessful probe.
If issued before a successful probe, or after a failed one, any current tool length reference is cleared. 

`$TPW` command is a shorthand for `T`ool `P`robe `W`orkpiece. This command is only available in mode 1 and 2 and is used to start a probing sequence in order to change the dynamic tool offset for the new tool. It requires a tool length sensor of some form, typically on the workpiece itself.

---
2024-09-25
