These are some examples that can be used

# Button
A button is like switch except that there is no ON and OFF state. This can be fixed in the sitemap with a mapping. Just add
> mappings=[ON="Go!"]

when you define a button.

# Temperature control
It's for a touch display with address 31. It can switch the mode and/or set the temperature directly.

Relay channel 2 on address 23 is used to control the heater.

>        Frame label="Heating" {
>           Switch   item=HeaterMode_31 mappings=[2=Day, 3=Night]
>           Setpoint item=HeaterTemperature_31 step=0.5 minValue=15 maxValue=30
>           Text     item=Temperature_31
>           Text     item=Relay_23_02
>        }
