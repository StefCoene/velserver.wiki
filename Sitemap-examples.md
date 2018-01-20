These are some examples that can be used in OpenHAB in your .sitemap file.

# Button
A button is defined as switch in OpenHAB except that there is no ON and OFF state for button. This can be fixed in the sitemap with a mapping. Just add
> mappings=[ON="Go!"]

when you define a button. It will show the text `Go!` and when you tap on it, the corresponding Velbus button will receive a push message.

# Temperature control
This is an example for using  touch display with address 31 for temperature control. It can switch the heater/cooler mode, the mode and/or set the target temperature directly.
When selecting the mode, the target temperature is configured based on the mode settings, but can manually be overruled.

Relay channel 2 on address 23 is used to control the heater.

>        Frame label="Heating" {
>           Switch   item=TemperatureMode_31 mappings=[2=Day, 3=Night]
>           Switch   item=TemperatureCoHeMode_31 mappings=[0=Heating, 1=Cooling]
>           Setpoint item=TemperatureTarget_31 step=0.5 minValue=15 maxValue=30
>           Text     item=Temperature_31
>           Text     item=Relay_23_02
>        }

# Temperature graphs
If you add this to your velserver openhab.cfg config file:
> GROUP_G_TEMPERATURE_ALL    = %^Temperature_.+

The group TEMPERATURE_ALL will contain all Velbus temperatures.
You can graph them if you include this in your OpenHAB sitemap.cfg:

> Chart item=G_TEMPERATURE_ALL     period=W refresh=300 service="jdbc"

# Velbus group
I group the Velbus items and put them in the sitemap:

OpenHAB config file sitemap.cfg:
>     Frame label="Group rules" {
>        Group item=G_ALL
>        Group item=G_DIMMERS_ALL
>        Group item=G_BLINDS_ALL
>        Group item=G_TEMPERATURE_ALL
>        Group item=G_HEATER_ALL
>        Group item=G_RELAY_ALL
>        Group item=G_COUNTER_ALL
>        Group item=G_BUTTON_ALL
>     }

velserver config file openhab.cfg:

>      GROUP_G_DIMMERS_ALL        = %^Dimmer.+
>      GROUP_G_BLINDS_ALL         = %^Blind.+
>      GROUP_G_TEMPERATURE_ALL    = %^Temperature.+
>      GROUP_G_HEATER_ALL         = %^Heater.+
>      GROUP_G_RELAY_ALL          = %^Relay.+
>      GROUP_G_COUNTER_ALL        = %^Counter.+ %^Divider.+
>      GROUP_G_COUNTERCURRENT_ALL = %^CounterCurrent.+
>      GROUP_G_BUTTON_ALL         = %^Button.+
>      GROUP_G_ALL                = %.