This describes the components of a velserver setup.

# 1: Physical connection to Velbus installation
A RS232 ([VMBRSUSB](https://www.velbus.eu/products/view/?id=378568) and/or USB connection ([VMBRSUSB](https://www.velbus.eu/products/view/?id=378568) or [VMB1USB](https://www.velbus.eu/products/view/?id=365968)) is required to connect to a Velbus installation. If you do this on your computer, you can use [VelbusLink])https://www.velbus.eu/products/velbuslink/) to configure your Velbus installation.
But the disadvantage of this is that only a single application can do this.

The solution is to use a Velbus TCP server. This is a piece of software that you run on the computer connected with RS323 or USB to your Velbus installation. The benefit is that multiple programs can do this concurrently.
And an other benefit is that you can do this on a computer or Raspberry PI and put it somewhere out of sight and connect to it from anywhere in your network.
In theory you can also use the [Home Center from Velbus][https://www.velbus.eu/products/view/?id=409732&] but that's never tested.

VelbusLink can use this Velbus TCP server, but velserver can do this too, at the same time.

See https://github.com/StefCoene/velserver/wiki/TCP-server-for-Velbus for the possibilities.

# 2: Persistent storage
Velserver needs some persistent storage to store information like modules, names, status, ... Otherwise the state, names, settings, ... are lost when you can restart velserver. The persistent storage is also used for internal communication.

## 2a:SQLite
When no MySQL database is available, velserver can use dbi:SQLite to store the information.
This can be an option if you want to run velserver on Windows and you don't want to bother to install a MySQL server on your computer.

This is the most easy solution since it requires no configuration but only an extra perl module.

## 2b: MySQL database
A MySQL database can be used. In the beginning I recommended this for persistent storage, but the SQLite solution is also stable and fast. One of the benefits of the MySQL database is that it can be queried with external tools if needed. But most of the information is also available through a (basic) web service in json format.

# 3: logger.pl
This is a daemon that should be running all the time. It uses the Velbus TCP server to connect to your Velbus installation. It monitors all the messages on the bus.

The message is parsed and processed. Depending on the message, information is forwarded to OpenHAB and/or stored in the persistent storage.

# 4: Web service
Velserver provides a web service that can be used to query the status of channels and to send commands to the Velbus installation. This web service is also used by OpenHAB to send commands to the Velbus modules and read the state of the channels.

## 4a: apache cgi-bin
You can use apache for the web service. This is the fastest option if your server can handle it.
For a PI, 4b is faster because spawning a command on each request is very costly.

## 4b: webserver.pl
This is a daemon that can be run instead of full-blown apache installation. It can be used it you are running velserver on Windows and you don't want to install apache.
It's also easier to configure since you don't need any configuration changes.

It's also faster on a PI then apache because it spawns a thread for each request. If you use the cgi-bin solution a new process needs to be spawned on each request.

# 5: OpenHAB
Velserver is developed for integration with OpenHAB. Velserver can generate the required items file so all channels are known to OpenHAB as items.

Messages on the Velbus installation that are changes are forwarded to the corresponding OpenHAB items in real-time via the OpenHAB REST API.