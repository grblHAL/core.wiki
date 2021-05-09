### grblHAL core

The grblHAL core is common to all drivers and is where such tasks as gcode parsing, trajectory planning and step generation takes place. No large changes or code refactoring is currently on the roadmap except:

- [ ] Probe protection - work started a while back, tricky to get right. Requires driver changes as the probe input pin must be interrupt capable and signal back to the core when the probe is hitting something when it should not. An optional probe connected input will also be supported in the core when this is completed.

### Drivers

Add support for more of the optional features and plugins to additional drivers. No particular priorities made except for adding spindle sync and plasma support to the iMXRT1062 \(Teensy 4.x\) driver. Is a feature missing from your favourite processor? Open an issue and request it, or add it yourself and create a pull request.  
Some [plugins](https://github.com/grblHAL/plugins) or features will be easy to add, some harder and some not possible to add at all.  
__Note:__ available processor peripherals such as timers and GPIO pins will limit what is possible to add.

Drivers planned:

- [x] STM32F446 on a [NUCLEO-F446RE](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) board. This is likely to become a part of the existing STM324xx driver. I am considering creating a breakout board similar to my [CNC BoosterPack](https://github.com/terjeio/CNC_Boosterpack) for the ST morpho extension bus found on the Nucleo boards.

- [ ] STM32F756 on a [NUCLEO-F756RE](https://www.st.com/en/evaluation-tools/nucleo-f756zg.html) board. Has plenty of GPIO pins and cabled ethernet. Can use Arduino UNO V3 format breakout boards...

- [ ] Cypress PSoC 6 on a [CY8CPROTO-063-BLE](https://www.cypress.com/documentation/development-kitsboards/psoc-6-ble-prototyping-kit-cy8cproto-063-ble) card.  
This is a dual processor core, I may add a LCD display with code running on the M0 core. Delegating step generation to a separate core is also something I want to try...

Driver enhancements:

- [ ] Add uniform way to specify ganged/auto-squared axes to _my_machine.h_. Add this option to drivers capable of handling it.

- [ ] Add generic crossbar for assigning some GPIO pins to function via run-time configuration. Needs core changes for handling settings?

- [ ] Verify spindle sync option for MSP432, iMXRT1062 and STM32F4xx drivers. Add more drivers?

### Plugins

- [ ] [Encoder](https://github.com/grblHAL/Plugin_encoder) - use quadrature encoder(s) to adjust overrides or for jogging. Support for jogging is outstanding and would be a good challenge for somebody to complete. 

- [x] [Odometers](https://github.com/grblHAL/Plugin_odometer) - first version completed. Logs distance travelled per axis, machining time and spindle on time.

- [ ] [Plasma/THC](https://github.com/grblHAL/Plugin_plasma) - work started, testers invited.

- [ ] [OpenPNP](https://github.com/grblHAL/Plugin_OpenPNP) - work started, testers invited. Adds a small number of Marlin specific M-codes, needs a simple core change to complete. Add as option to capable drivers.

---
2021-05-09
