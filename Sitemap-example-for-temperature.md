This is an example that can be bused in an openHAB sitemap.

It's for a touch display with address 31. It can switch the mode or set the temperature.

Relay channel 2 on address 23 is used to control the heater

>        Frame label="Heating" {
>           Switch   item=HeaterMode_31 mappings=[2=Day, 3=Night]
>           Setpoint item=HeaterTemperature_31 step=0.5 minValue=15 maxValue=30
>           Text     item=Temperature_31
>           Text     item=Relay_23_02
>        }
