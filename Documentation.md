# Velbus configuration
## Temperature sensor and counter
I recommend to change the Temperature Sensor settings for the touch displays and transmit the temperature on the bus every 60 seconds. The same for the counters of the VMB7IN module.

## Firware version
I found some bugs in some modules. This causes problems with the nae of channels (name was truncated to 15 characters). It's also possible that you have to upgrade the firmware if the module name is not detected.

These are the modules and the firmware levels I have in my setup. These combinations are working:
* VMB2BLE, 2 channel blind module: 1647
* VMB4DC, 0/1 to 10V dimmer controller module: 1509
* VMB4RYNO, 4 channel relay module with normal open contacts: 1409
* VMB7IN, 7 channel input module: 1439
* VMBGP4, One, two or four touch button smodule: 1521
* VMBGPOD, Touch panel with Oled display: 1521
* VMBPIRM, Mini PIR detector module: 1607

# Available commands
Commands can be find the `bin` directory.

## Command logger.pl
This is the daemon that should be running all the time.  It monitors the bus and uses the REST API of openHAB to push updates to openHAB. It also stores info in a mysql database.

I run it from screen so it runs in the background, but I can reconnect to the screen session to see what's happening.

To start logger.pl at boot, you can add this to `/etc/rc.local` before the `exit 0`:
> screen -d -m /home/velbus/velserver/bin/logger.pl

You can reconnect to the screen session with `screen -r`. For more information about screen, see http://www.pixelbeat.org/lkdb/screen.html

## Command commands.pl
This is can be used to send commands to the bus.
I use it for testing, but it can also used to trigger a scan or send the current date and time to the modules on the bus.
Use option `-o` to see a list of available options.

### commands.pl -o date
The date option can be used to put the current date and time on the bus. I recommend running this from the crontab at 4 'o clock in the morning so the correct time is transmitted to the modules after a change in the time caused by daylight savings.

Example crontab entry:
> 0 4 * * * /home/velbus/velserver/bin/commands.pl -o date

### commands.pl -o scan
This will trigger a scan by sending a scan message to each possible address

### commands.pl -o status
This will get the status of all found modules. It will try to detect module and channel names.

For the VMB7IN module, it will query the counter setting and configure the 4 first channels as either counter or button

### commands.pl -o openHAB
This will update the openHAB items file.

## Command pdf2txt.pl
This script reads the velbus protocol pdf files and extract all the information regarding the available commands. The result is saved in `Velbus_data_protocol_auto.pm`.

This info is used by `logger.pl` to process the velbus messages. It also used when a message is placed on the bus to find the correct priority.

# Config files
Commands can be find the `etc` directory.

## apache-velserver.conf
This config file can be used with apache so `http://your_host_/verlserver` points to the `www` directory. This website is a basic tool that can be used to see what velserver found out about your modules and channels. It can also be used to trigger a scan and generate the items file for openHAB.

If you change the sub directory `/velserver`, you also have to update the config file `etc/openHAB.cfg`

## mysql.cfg
This config file need 4 parameters so the scripts can connect to your mysql database:
* HOST = localhost: hostname or IP of your mysql server
* NAME = velbus: name of database
* USER = velbus: name of the user to connect to the database
* PASS = velbus: password for the user

## openHAB.cfg
This config file can be used to configure the openHAB paramaters:
* REST_URL = ht<span>tp://localhoss:8080/rest/items: REST API url of your openHAB installation
* BASE_URL = ht<span>tp://localhost/velserver/service.pl: url of you velserver installation, use by openHAB to pool for changes in the items
* ITEM_FILE = /etc/openhab2/items/velbus.items: item file that will be populated by velserver with velbus ite,s, make sure this file is writable by your webserver if you want to update this file from the website
* GROUP_<NAME> = values: you can have multiple lines of these, multiple values can be specified seperated by a space. If a value start with %, the remaining is interpreted as a perl regular expression. See the file in the source for examples.
* INCLUDE_AC_IN_NAME = yes: if you set this, the internal name will be printed in the velbus items file, comment out with a # to disable
* POLLING=3600: this specifies when openHAB will poll the items for changes, default = 60000000

## velbus.cfg
* LOGDIR = log: if you set this, logfiles will be created in this directory relative to the base directory (TODO: logfile rotation)
* HOST = localhost: this is the host or IP where velserv or an other TCPIP velbus server is running
* PORT = 3788: port of the velbus TCPIP server