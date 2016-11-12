# Velbus Modules
These are the modules that are known to my scripts. I don't have all these modules in my installation (only the one with **tested**), but when examing the protocol files they should work.
If you find a module that's not working, let me know.

From all the tested modules, it's possible to query the module and the name of the channels.
For 2 channel blind module VMB2BLE, I found a bug where the last part of the name of the second channel is wrong. In stead the last part of the name of the first channel is returned.

## 1-2-4 touch and OLED
* 1E VMBGP1: 1 touch 
* 1F VMBGP2: 2 touch 
* 20 VMBGP4: 4 touch (**tested**)
* 28 VMBGPOD: Touch panel with Oled display (**tested**)

I recommended to configure the modules so they broadcast the temperature every minute.
This broadcast will be picked up by velserver.

The type of the VMBGPOD module is 21 according to the protocol files. But my module is reporting type 28. So I think the protocol file is wrong. 

What works:
* query and set the heater mode
* query and set the temperature target
* get the temperature that's broadcasted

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

What works:
* dimmer up / down / stop
* query the position of the blind

## Relays
* 02 VMB1RY: Relay Module
* 08 VMB4RY: 4 channel relay module
* 10 VMB4RYLD: 4 channel relay module with direct load connections (**tested**)
* 11 VMB4RYNO: 4 channel relay module with normal open contacts (**tested**)

What works:
* query and set the output

## Input
* 22 VMB7IN: 7 channel input module (**tested**)
* 2A VMBPIRM: Mini PIR detector module (**tested**)