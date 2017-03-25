# Documentation
## Command `logger.pl`
This is the daemon that should be running all the time.  It monitors the bus and uses the REST API of openHAB to push updates to openHAB. It also stores info in a mysql database.

I run it from screen so it runs in the background, but I can reconnect to the screen session to see what's happening.

To start logger.pl at boot, you can add this to `/etc/rc.local` before the `exit 0`:
>   screen -d -m /home/velbus/velserver/bin/logger.pl
You can reconnect to the screen session with `screen -r`.

## Command `commands.pl`
This is can be used to send commands to the bus.
I use it for testing, but it can also used to trigger a scan or send the current date and time to the modules on the bus.
Use option `-o` to see a list of available options.

### `commands.pl -o date`
The date option can be used to put the current date and time on the bus. I recommend running this from the crontab at 4 'o clock in the morning so the correct time is transmitted to the modules after a change in the time caused by daylight savings.

Example crontab entry:
>     0 4 * * * /home/velbus/velserver/bin/commands.pl -o date

### `commands.pl -o scan`
This will trigger a scan by sending a scan message to each possible address

### `commands.pl -o status`
This will get the status of all found modules. It will try to detect module and channel names.

For the VMB7IN module, it will query the counter setting and configure the 4 first channels as either counter or button

### `commands.pl -o openHAB`
This will update the openHAB items file.

## Command `pdf2txt.pl`
This script reads the velbus protocol pdf files and extract all the information regarding the available commands. The result is saved in `Velbus_data_protocol_auto.pm`.

This info is used by `logger.pl` to process the velbus messages. It also used when a message is placed on the bus to find the correct priority.