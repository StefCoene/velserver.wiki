# Documentation
## Command `logger.pl`
This is the basic daemon that should be running all the time.
I run it from screen so it runs in the background, but I can reconnect to the screen session to see what's happening.
It monitors the bus and uses the REST API of openHAB to push updates to openHAB.

## Command `commands.pl`
This is can be used to send commands to the bus.
I use it for testing, but it can also used to trigger a scan or send the current date and time to the modules on the bus.
Use option -o to see a list of available options.

### commands.pl -o date
The date option can be used to put the current date and time on the bus. I recommend running this from the crontab at 4 'o clock in the morning so the correct time is transmitted to the modules after a change in the time caused by daylight savings.

Example crontab entry:
>     0 4 * * * /home/velbus/velserver/bin/commands.pl -o date

## Command `pdf2txt.pl`
This script reads the velbus protocol pdf files and extract all the information regarding the available commands.
The result is used by logger.pl to process the velbus messages.

