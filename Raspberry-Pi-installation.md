
I recently installed velserver on a new PI and these are the steps I did:

# General
* give your PI a fixed IP address in config file `/etc/dhcpcd.conf`:
>     # Custom static IP address for eth0.
>     interface eth0
>     static ip_address=192.168.1.3/24
>     static routers=192.168.1.1
>     static domain_name_servers=192.168.1.10

* Uninstall unwanted software and install some extra needed packages:
>     apt update
>     apt upgrade
>     apt-get remove 'libreoffice-*' wolfram-engine sonic-pi nano
>     apt-get autoremove
>     apt-get install nmon screen vim 
>     apt-get clean

# OpenHAB
## Java
From https://blog.benjamin-cabe.com/2016/04/05/installing-the-zulu-open-source-java-virtual-machine-on-raspberry-pi:
>     mkdir /usr/local/zulu
>     tar xvzf ezdk-1.8.0_112-8.19.0.31-eval-linux_aarch32hf.tar.gz -C /usr/local/zulu/
>     update-alternatives --install /usr/bin/java java /usr/local/zulu/bin/java 100
>     update-alternatives --config java

## Installation
From http://docs.openhab.org/installation/linux.html#package-repository-installation:

>     wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
>     echo 'deb http://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list
>     apt update
>     apt-get install openhab2
>     /bin/systemctl daemon-reload
>     /bin/systemctl enable openhab2.service

## Configuration
* Config file: `/etc/openhab2/addons.cfg`

I want astro binding for sunrise and sunset and I have a Nest protect.
I want mysql persistent for graphs.
We need http binding and jsonpath transformation for velserver.

>     binding = astro,http1,nest1
>     persistence = mysql
>     transformation = jsonpath

* Config file: `/etc/openhab2/services/mysql.cfg`
Use the appropriate settings for you environment.
>     url=jdbc:mysql://mysql:3306/openhab
>     user=openhab
>     password=openhab
>     reconnectCnt=10

# velserver
## General
* I assume velserver will be installed in /home/velbus
* Go to /home/velbus and pull the git repository:
>     mkdir /home/velbus
>     cd /home/velbus
>     git pull https://github.com/StefCoene/velserver
* Make the openHAB items file and make sure we can update it from the website (TODO: better security):
>     touch /etc/openhab2/items/velbus.items
>     chown www-data: /etc/openhab2/items/velbus.items
* Install apache2 ad some extra modules we need:
>     apt-get install libdbi-perl libhttp-message-perl libwww-perl libdbd-mysql-perl libjson-perl
>     apt-get install apache2
* Configure apache:
>     ln -s /home/velbus/velserver/etc/apache-velserver.conf /etc/apache2/sites-enabled/001-apache-velserver.conf
>     apt-get install apache2 libcgi-session-perl
>     a2enmod cgi
>     service apache2 restart

## velserv
* compile velserv if needed
* TODO: start script
>     cd /home/velbus/velserver/src
>     gcc -o velserv velserv.c -lpthread

## crontab
* You can add this entry to your crontab for time sync:
>     0 4 * * * /home/velbus/velserver/bin/commands.pl -o date