# Velbus Modules
These are the modules that are known to my scripts. I don't have all these modules in my installation, but when examing the protocol files they should work.
If you find a module that's not working, let me know.

## 1-2-4 touch and OLED
* VMBGP1: 1 touch 
* VMBGP2: 2 touch 
* 20 VMBGP4: 4 touch (tested)
* 28 VMBGPOD: Touch panel with Oled display (tested)

I recommended to configure the modules so they broadcast the temperature every minute.

What works:
* query and set the heater mode
* query and set the temperature target
* get the temperature that's broadcasted

## Dimmers
* 07
* 0F
* 12 VMB4DC: 0/1 to 10V dimmer (tested)
* 14
* 15

## Blind
* 03
* 09
* 1D VMB2BLE: 2 channel blind module

## Relays
* 02
* 08
* 10 VMB4RYLD: 4 channel relay module with directload connections (tested)
* 11 VMB4RYNO: 4 channel relay module with normalopen contacts (tested)

## Input
* 22 VMB7IN: 7 channel input module (tested)
* 2A VMBPIRM: Mini PIR detector module (tested)