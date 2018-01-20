# General
Most of the config files are ready to use like they are found on GitHub.

The values in these document are the default values for the variables.

# etc/apache-velserver.conf
If you use apache cgi-bin for the web service, you have to include this file in your apache config file. If you choose to use webserver.pl instead, you can ignore this config file.

`ln -s apache-velserver.conf /etc/apache2/sites-enabled/001-apache-velserver.conf`

This config file makes `/velserver` available in apache. You can change this, but then you also have to change parameter `BASE_URL` in config file `openHAB.cfg`.

# etc/logrotate-velserver.cfg
Velserver creates log files in the `log` directory. If you don't rotate these log file, they will keep growing and fill up the file system.

Logrotate can be used to rotate these log files. Just create the needed symlink:

`ln -s logrotate-velserver.cfg /etc/logrotate.d/velserver`

# etc/mysql.cfg
This config file is used to specify how velserver can contact the MySQL server.

If this config file is not found, SQLite is used for persistent storage. This has the benefit that you don't nee to run a MySQL server. This is also the preferred option if you run velserver on Windows so you don't have to hassle to install a MySQL server and the mysql perl modules.

The scripts were original developed for MySQL as persistent storage, but currently, I use SQLite and this is fast and stable enough in my setup.

## HOST, PORT, NAME, USER & PASS
```
HOST = localhost
```
This is the host running the MySQL server.

```
PORT = 3306
```
This is the port used by the MySQL server.

```
NAME = velbus
```
This is de MySQL database.

```
USER = velbus
PASS = velbus
```
This is the username and password used to connect to the database.

## ENABLE_RAWMESSAGE_LOGGING
```
ENABLE_RAWMESSAGE_LOGGING = true
```
I don't recommend enabling this. This will log all raw velbus messages to the MySQL database. And this is a lot of data!.

**2018-01-20**: I removed this option

# etc/openHAB.cfg
## REST_URL
```
REST_URL = http://localhost:8080/rest/items
```
This is the OpenHAB REST API url used by logger.pl to push changes on the bus to OpenHAB.

## BASE_URL & POLLING
```
BASE_URL = http://localhost/velserver/service.pl
```
This is the URL used by OpenHAB to connect to the verlserver web service to send messages to velbus and poll for the status of the velbus items.

You have to change this if you use apache cgi-bin or webserver.pl. See at the bottom of this page for examples.

```
POLLING=3600
```
This determines the interval used by OpenHAB to poll for the status of the Velbus items.

If you set this to 0, no polling this done. If you do this, I recommend to use `commands.pl` to push the status of the Velbus items regularly (every 15 minutes) or so to OpenHAB. In theory, every change should already be pushed, but then you miss the state of not-changed channels.

## ITEM_FILE & GROUP_
```
ITEM_FILE = /etc/openhab2/items/velbus.items
```
This parameter should point to the items file op OpenHAB that will filled up with all the found Velbus channels. If you want to update this file from the browser when using apache cgi-bin (see log file `logrotate-velserver.cfg`), make sure that apache is allowed to update this file. Best way is to make the user that runs apache owner of this file with `chown`.

```
GROUP_G_DIMMERS_ALL        = %^Dimmer_.+
GROUP_G_BLINDS_ALL         = %^Blind_.+
GROUP_G_TEMPERATURE_ALL    = %^Temperature_.+
GROUP_G_TEMPMODE_ALL       = %^TemperatureMode_.+
GROUP_G_HEATER_ALL         = %^TemperatureTarget_.+
GROUP_G_RELAY_ALL          = %^Relay_.+
GROUP_G_COUNTER_ALL        = %^Counter_.+ %^Divider_.+
GROUP_G_COUNTERCURRENT_ALL = %^CounterCurrent_.+
GROUP_G_BUTTON_ALL         = %^Button_.+
GROUP_G_BUTTONLONG_ALL     = %^ButtonLong_.+
GROUP_G_SENSOR_ALL         = %^Sensor_.+
GROUP_G_ALL = %.
```

These are the default values in the config file. The `GROUP_` parameters are parsed when creating the velbus items file and determines to which group the item will belongs. The rest of the parameter is the name of the OpenHAB group. Each item is matched against the value. A `%` indicates that the rest is a regular expression. Different values can be supplied with a space a separator.

These groups should be created in OpenHAB. This is the responsibility for the user. Example file:

> /etc/openhab2/items/velbus_group.items 

```
Group G_DIMMERS_ALL <slider>
Group G_TEMPERATURE_ALL <temperature>
Group G_TEMPMODE_ALL
Group G_HEATER_ALL <temperature>
Group G_BUTTON_ALL
Group G_BUTTONLONG_ALL
Group G_SENSOR_ALL
Group G_RELAY_ALL
Group G_BLINDS_ALL "Rollen" <rollershutter>
Group G_COUNTER_ALL
Group G_COUNTERCURRENT_ALL
Group G_ALL
```

## INCLUDE_ITEM_IN_NAME & INCLUDE_MODULENAME_IN_NAME
```
INCLUDE_ITEM_IN_NAME = yes
INCLUDE_MODULENAME_IN_NAME = yes
```
These options are by default commented out.

The name of the item is normally the name of the channel. With `INCLUDE_ITEM_IN_NAME`, the item name is included in the name. This can be handy of you are playing around with OpenHAB and rules to get the item name quickly.

The parameter `INCLUDE_MODULENAME_IN_NAME` can be set to include the name of the module in the name of the item. This can also be handy in some cases.

# etc/velbus.cfg
## HOST & PORT
```
HOST = localhost
PORT = 3788
```
Parameters HOST and PORT can be used to define the server and port where velbus TCPIP daemon runs.

## LOGDIR
```
LOGDIR = log
```
This is the directory where the log files are created. This is relative to the directory where the scripts are installed.

## ENABLE_RAWMESSAGE_LOGGING
```
ENABLE_RAWMESSAGE_LOGGING = true
```
If you set this to true, the raw messages are logged to the log file raw.log in the log file directory.                                 

# etc/velserver.cfg
## WEBSERVERPORT
```
WEBSERVERPORT = 80
```
This is the port used by webserver.pl, the built-in webserver.

You can change this if you run webserver.pl but also apache or an other webserver that occupies port 80.
If you change this, you also have to change the parameter `BASE_URL` in config file `openHAB.cfg` and add the port to the URL.

If you don't use webserver.pl but the apache cgi-bin, you can ignore this parameter.

Example, if you use webserver.pl on port 81, set `BASE_URL` in `openHAB.cfg` to `http://localhost:81/service`

Example, if you use apache + cgi-bin, set `BASE_URL` in `openHAB.cfg` to `http://localhost/velserver/service.pl`