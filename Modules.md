# Velbus Modules
These are the modules that are known to my scripts. I don't have all these modules in my installation (only the one with **tested**), but when checking the protocol files all these modules should be correctly detected.

From all the tested modules, it's possible to query the module and the name of the channels.
For 2 channel blind module VMB2BLE, I found a bug where the last part of the name of the second channel is wrong. Instead the last part of the name of the first channel is returned. Just update the firmware to the latest version to get a fix.

For the non-tested modules, the name detecting of modules and channels should work since these are standard messages. If you find a module that's not working, let me know.

This is a list of all modules:

| Name | Type | Info | Support | 
| --- | --- | --- | --- | 
| VMB8PB | 01 | 8-Channel Push Button Module |
| VMB1RY | 02 | Relay Module |
| VMB1BL | 03 | Blind Control Module |
| VMB6IN | 05 | 6-Channel Input Module |
| VMB1DM | 07 | Dimmer module |
| VMB4RY | 08 | 4 channel relay module |
| VMB2BL | 09 | 2-channel Blind Control Module |
| VMB8IR | 0A | Infrared remote control receivermodule |
| VMB4PD | 0B | PUSH BUTTON AND TIMER PANEL |  
| VMB1TS | 0C | Temperature Sensor Module |
| VMB1TC | 0D | TemperatureController Module |  
| VMB1TC | 0E | TemperatureController Module |
| VMB1LED | 0F | PWM LED strip dimmer module |
| VMB4RYLD | 10 | 4 channel relay module with directload connections | tested | 
| VMB4RYNO | 11 | 4 channel relay module with normalopen contacts | tested | 
| VMB4DC | 12 | 0/1 to 10V dimmer controller module | tested | 
| VMBLCDWB | 13 | Multi page push button module |
| VMBDME | 14 | Dimmer module |
| VMBDMI | 15 | Velbus dimmer for resistive orinductive load |
| VMB8PBU | 16 | Push button interface module |
| VMB6PBN | 17 | Push button interface modulefor 4 or 6 NIKO push buttons |
| VMB2PBN | 18 | Push button modulefor 1 or 2 NIKO push buttons |
| VMB2BLE | 1D | 2 channel blind module | tested | 
| VMBGPx: VMBGP1 | 1E | **One**, two or four touch buttonsmodule | tested | 
| VMBGPx: VMBGP2 | 1F | One, **two** or four touch buttonsmodule | tested | 
| VMBGPx: VMBGP4 | 20 | One, two or **four** touch buttonsmodule | tested | 
| VMB7IN | 22 | 7 channel input module | tested | 
| VMBGPOD | 28 | Touch panel with Oled display | tested | 
| VMB1RYNOS | 29 | 1 channel relay module |
| VMBPIRM | 2A | Mini PIR detector module | tested | 
| VMBPIRC | 2B | Ceiling PIR detector module |
| VMBPIRO | 2C | Outdoor PIR detector module |
| VMBGP4PIR | 2D | Four touch buttons with PIR detectormodule |
| VMB1BLS | 2E | 1 channel blind module |

# Detail
## 1-2-4 touch and OLED
* 1E VMBGP1: 1 touch 
* 1F VMBGP2: 2 touch 
* 20 VMBGP4: 4 touch (**tested**)
* 28 VMBGPOD: Touch panel with Oled display (**tested**)
* 2D VMBGP4PIR: Four touch buttons with PIR detectormodule

I recommend to configure the modules so they broadcast the temperature every minute. You can use commands.pl to push this setting to each module in your installation.
This broadcast will be picked up by logger.pl and logged.

The type of the VMBGPOD module is 21 according to the protocol files. But my module is reporting type 28. So I think the protocol file is wrong. **Update**: protocol file is updated, type is 28 indeed.

What works:
* query and set the heater mode and so the temperature target
* query and set the temperature target and so overrule the temperature set by the heater mode
* get the temperature that's broadcast
* pick up short and long press

## Dimmers
* 07 VMB1DM: Dimmer module
* 0F VMB1LED: PWM LED strip dimmer module
* 12 VMB4DC: 0/1 to 10V dimmer (**tested**)
* 14 VMBDME: Dimmer module
* 15 VMBDMI: Dimmer for resistive or inductive load

What works:
* query and set the dimmer value

## Blind
* 03 VMB1BL: Blind module
* 09 VMB2BL: 2-channel blind module
* 1D VMB2BLE: 2 channel blind module (**tested**)
* 2E VMB1BLS: 1 channel blind module

What works:
* blind up / down / stop
* query the position of the blind

## Relays
* 02 VMB1RY: Relay Module
* 08 VMB4RY: 4 channel relay module
* 10 VMB4RYLD: 4 channel relay module with direct load connections (**tested**)
* 11 VMB4RYNO: 4 channel relay module with normal open contacts (**tested**)
* 29 VMB1RYNOS: 1 channel relay module

What works:
* query and set the relay state

## Input
* 05 VMB6IN: 6-Channel Input Module
* 16 VMB8PBU: Push button interface module
* 17 VMB6PBN: Push button interface module for 4 or 6 NIKO push buttons
* 18 VMB2PBN: Push button module for 1 or 2 NIKO push buttons
* 22 VMB7IN: 7 channel input module (**tested**)
* 2A VMBPIRM: Mini PIR detector module (**tested**)

What works:
* for VMB7IN: configure the first 4 inputs as button or counter based on the Divider, get the unit type, calculate current throughput
 
## Other
* 0A VMB8I: Infrared remote control receivermodule
* 0B VMB4PD: PUSH BUTTON AND TIMER PANEL
* 0C VMB1TS: Temperature Sensor Module
* 0D VMB1TC: Temperature Controller Module
* 0E VMB1TC: Temperature Controller Module

* 2B VMBPIRC: Ceiling PIR detector module	
* 2C VMBPIRO: Outdoor PIR detector module