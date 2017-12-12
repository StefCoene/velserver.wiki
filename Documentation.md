# Velbus configuration
## Temperature sensor and counter
I recommend to change the Temperature Sensor settings for the touch displays and transmit the temperature on the bus every 60 seconds. The same for the counters of the VMB7IN module.

## Firmware version
I found some bugs in some modules. This causes problems with the channel names (name was truncated to 15 characters). It's also possible that you have to upgrade the firmware if the module name is not detected.

These are the modules and the firmware levels I have in my setup. These combinations are working:
* VMB2BLE, 2 channel blind module: 1647
* VMB4DC, 0/1 to 10V dimmer controller module: 1509
* VMB4RYNO, 4 channel relay module with normal open contacts: 1409
* VMB7IN, 7 channel input module: 1439
* VMBGP4, One, two or four touch buttons module: 1521
* VMBGPOD, Touch panel with OLED display: 1521
* VMBPIRM, Mini PIR detector module: 1607

# Available commands
Commands can be find the `bin` directory.

## Command logger.pl
This is the daemon that should be running all the time.  It monitors the bus and uses the REST API of openHAB to push updates to openHAB. It also stores info in a MySQL database.

I run it from screen so it runs in the background, but I can reconnect to the screen session to see what's happening.

To start logger.pl at boot, you can add this to `/etc/rc.local` before the `exit 0`:
> screen -d -m /home/velbus/velserver/bin/logger.pl

You can reconnect to the screen session with `screen -r`. For more information about screen, see http://www.pixelbeat.org/lkdb/screen.html

## Command webserver.pl
When you run this, a mini webserver is started. This can replace the apache + cgi-bin modules.
This can be handy if you want to run these scripts on windows since you only need perl with the default modules.

It is also faster on a Pi because spawning a new process for each request takes some time if you use apache2 + cgi-bin. With webserver.pl, a thread is spawned and this is much faster.

If you use this, then you need to set `BASE_URL = http://localhost/service` in `openHAB.cfg` (change localhost to the ip or name of the server where you run webserver.pl). This is the URL used by OpenHAB.

Also make sure the port (by default = 80) is not used by apache. So either sop or uninstall apache.

To start webserver.pl at boot, you can add this to `/etc/rc.local` before the `exit 0`:
> screen -d -m /home/velbus/velserver/bin/webserver.pl

You can reconnect to the screen session with `screen -r`. For more information about screen, see http://www.pixelbeat.org/lkdb/screen.html

## Command commands.pl
This is can be used to send commands to the bus.
I use it for testing, but it can also used to trigger a scan or send the current date and time to the modules on the bus.
Use option `-o` to see a list of available options.

### commands.pl -o date
The date option can be used to put the current date and time on the bus. I recommend running this from the crontab at 4 'o clock in the morning so the correct time is transmitted to the Velbus modules after a change in the time caused by daylight savings.

Example crontab entry:
> 0 4 * * * /home/velbus/velserver/bin/commands.pl -o date

### commands.pl -o scan
This will trigger a scan by sending a scan message to each possible address.

### commands.pl -o status
This will get the status of all found modules and channels. It will detect the module and channel names.

For the VMB7IN module, it will query the counter setting and configure the 4 first channels as either counter or button based on the pulse setting. If this is set to 'Disabled', the channel will be configured as a button.

### commands.pl -o openHAB
This will update the openHAB items file.

## Command pdf2txt.pl
This script reads the Velbus protocol pdf files and extract all the information regarding the available commands. The result is saved in `Velbus_data_protocol_auto.pm`. There is no reason for a 'normal' user to run this command.

This info is used by `logger.pl` to process the Velbus messages. It is also used when a message is placed on the bus to find the correct priority.

# Config files
Config files can be found the `etc` directory.

## apache-velserver.conf
This config file can be used with apache so `http://your_host_/verlserver` points to the `www` directory. This website is a basic tool that can be used to see what velserver found out about your modules and channels. It can also be used to trigger a scan and generate the items file for openHAB.

This website has also a webservice that will be used by OpenHAB to poll for the status of the channels and send commands to the Velbus modules.

If you change the sub directory `/velserver`, you also have to update the config file `etc/openHAB.cfg`.

## logrotate-velserver.cfg
This logfile can be used by logrotate so the logfiles are rotate on Linux. I recommend creating a symbolic link if you want to use logrotate to rotate the logfiles:
> ln -s /home/velbus/velserver/etc/logrotate-velserver.cfg /etc/logrotate.d/velserver

## mysql.cfg
This config file need 4 parameters so velserver can connect to your MySQL database:
* HOST = localhost: hostname or IP of your MySQL server
* NAME = velbus: name of database
* USER = velbus: name of the user to connect to the database
* PASS = velbus: password for the user

If this config file does not exist, a SQLite database will be created in the `db/` directory. This can be handy if you want to run these scripts on Windows or on Linux if you don't have a MySQL server running.

This database is only used to cache information and can be deleted and recreated if needed.

## openHAB.cfg
This config file can be used to configure the openHAB parameters. If OpenHAB is not running on the same host as velserver, change this to correct ip or names.
* REST_URL = ht<span>tp://localhost:8080/rest/items</span>: REST API url of your openHAB installation
* BASE_URL = ht<span>tp://localhost/velserver/service.pl</span>: url of your velserver installation, used by OpenHAB to poll for changes. If you use the built-in webserver (`bin/webserver.pl`) then this is of the form ht<span>tp://localhost/service</span>
* ITEM_FILE = /etc/openhab2/items/velbus.items: item file that will be populated by velserver with Velbus items, make sure this file is writable by your webserver if you want to update this file from the website. Example for windows: C:/velserver/etc/velbus.items
* GROUP_<NAME> = values: you can have multiple lines of these, multiple values can be specified separated by a space. If a value start with %, the remaining is interpreted as a perl regular expression. See the file in the source for examples.
* INCLUDE_AC_IN_NAME = yes: if you set this, the internal name will be printed in the Velbus items file, comment out with a # to disable
* POLLING=3600: this specifies the polling interval OpenHAB will use to poll the items for changes, default = 3600

## velbus.cfg
* LOGDIR = log: if you set this, logfiles will be created in this directory relative to the base directory
* HOST = localhost: this is the host or IP where velserv or an other TCPIP velbus server is running
* PORT = 3788: port of the velbus TCPIP server
