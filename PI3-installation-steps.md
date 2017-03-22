# Raspberry Pi installation
I recently installed velserver on a new PI and these are the steps I did:

## General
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

## OpenHAB
### Installation
http://docs.openhab.org/installation/linux.html#package-repository-installation

>     wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
>     echo 'deb http://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list
>     apt update
>     apt-get install openhab2
>     /bin/systemctl daemon-reload
>     /bin/systemctl enable openhab2.service

### Configuration
Config file: `/etc/openhab2/addons.cfg`
>     binding = astro,http1,nest1
>     persistence = mysql,rrd4j
>     transformation = jsonpath
>     misc = openhabcloud

/etc/openhab2/services/mysql.cfg
## velserver
