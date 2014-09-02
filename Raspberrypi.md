This page will guide you to install a server on a Raspberry Pi with a wiki and eLabFTW for managing your experiments and database (plasmids, chemicals, crystals, _etc…_).


# Getting a Raspberry Pi
For about 50€ you can have your own server !

Here are the references to buy it on Radiospares.com :

* Raspberry Pi Type B 512 Mo (the server itself)
* Ref : 756-8308
* Price : 27,40€
***

* Lexar 16Gb 200X Secure Digital Card (the storage card)
* Ref : 774-3173
* Qté: 1Price : 16,93€
***

* Alimentation, fiche, UE, ErP, 5V 1,2AUSB (the electrical plug)
* Ref : 726-3053
* Price : 5,75€
***

* Raspberry Pi Type B Case, Black (the case)
* Ref : 764-4389
* Price : 5,07€

# Installing a GNU/Linux distribution on the SD card
I will only describe the steps from a Mac OS X or GNU/Linux computer. You can't trust windows to do this kind of stuff.

## Download the latest Raspbian
Raspbian is [Debian](http://www.debian.org) for a Raspberry Pi.

Follow [this link](http://downloads.raspberrypi.org/raspbian_latest) to download the latest version of Raspbian.

## Unzip the file you just downloaded :
* Mac : double-click on it
* GNU/Linux : unzip 2013-07-26-wheezy-raspbian.zip

## Putting the image on the SD card
* Plug the SD card in your computer
* Open a Terminal window (on Mac there is an Application called Terminal)
* Type :

~~~sh
df -h
~~~

* Spot your SD card name (something like /dev/sdb1, /dev/mmcblk0 or /dev/disk1s1)
* Umount it :
** Mac : diskutil umount /Volumes/Untitled
** GNU/Linux : sudo umount /dev/<NAME OF THE DEVICE>
* Now we will copy the image, be **very** careful with this step, as you can loose all your data if you select the wrong device !

~~~sh
sudo dd bs=1M if=/path/to/2013-07-26-wheezy-raspbian.img of=/dev/<NAME OF THE DEVICE>
~~~

IMPORTANT : use the name like /dev/mmcblk0 and not /dev/mmcblk0p1.
Or use /dev/sdc and not /dev/sdc1 !

Do not put a partition number, it will fail.
* Wait.
* When it is done, remove the SD card from the computer.

# First configuration
## Connecting to the RPI
Connect the raspberry pi with a network cable and ssh to it :

~~~sh
ssh pi@12.34.56.78
~~~

If you don't know the IP address, you can try to find it on the network with arp like so :

~~~sh
arp -a | grep b8:27:eb | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}'
~~~
This will give you the IP addresses of all RPI on the network.

The password is `raspberry`.

## Connecting without a password with a SSH key
Create a folder for ssh on the RPI

~~~sh
mkdir .ssh
~~~
Then exit this shell by typing `exit` or pressing Ctrl+d. You are now back on your computer.
Create the same folder on your local machine using the same command.

Now we will create a private and a public ssh keys :

~~~sh
ssh-keygen -t rsa -C "your_email@example.com"
~~~
Don't enter a passphrase.

Now we will copy the ssh public key to the RPI :

~~~sh
scp .ssh/id_rsa.pub pi@12.34.56.78:.ssh/authorized_keys
~~~
Now when you do :

~~~sh
ssh pi@12.34.56.78
~~~
You won't be asked for a password ;)

## Updating and stuff
### Change your password

~~~sh
passwd
~~~
Put a password for the root user also :

~~~sh
sudo su -
passwd
~~~

Now update the packages (you are still with the root user) :

~~~sh
apt-get update
apt-get upgrade
~~~
If you are behind a proxy :

~~~sh
# nano /etc/apt/apt.conf.d/80proxy
Add this line :
Acquire::http::proxy "http://proxy.company.com:3128";
~~~

When everything is updated, expand the partitions and reboot :

~~~sh
raspi-config
reboot
~~~

One other thing you might want to do is install zsh and replace bash.

# Installing a LAMP stack (Apache, MySQL, PHP)

~~~sh
sudo apt-get install apache2 mysql-server mysql-client php5 libapache2-mod-php5 php5-mysql phpmyadmin php5-xcache
~~~
* Apache is the server (that will server webpages requested by a browser)
* MySQL is the database (where you store data) **IMPORTANT** you need at least version 5.6 of MySQL or version 10.0 of MariaDB. For raspberry pi, you need to compile MySQL 5.6 from source as there is no package available in the repos. It's a pain, but it's doable. The [drop install](https://github.com/NicolasCARPi/drop-elabftw) is now the easiest method
* PHP is a server-side language allowing you to grab data from MySQL
* PHPMyAdmin is a friendly interface for MySQL administration
* XCache is to make php go faster (by caching bytecode).

# Installing eLabFTW
~~~sh
sudo apt-get install git
~~~
And then follow the instructions [here](https://github.com/NicolasCARPi/elabftw/#readme).

# Installing a wiki
[Mediawiki](https://www.mediawiki.org/wiki/MediaWiki) is the best wiki out there (it's the one powering Wikipedia !). But it's huge and can be quite slow on a Raspberry.

Two solutions :
* Install Mediawiki and tweak the caching config to improve page load
* Install a lightweight wiki.

In our lab, we have mediawiki, basically, in your LocalSettings.php, change the value of $wgMainCacheType to CACHE_ACCEL and make sure that the directory specified in $wgCacheDirectory is writable by www-data (the Apache server).
If you installed xcache like I told you to do previously, it should work fine.

To install Mediawiki, read [the official configuration](https://www.mediawiki.org/wiki/Installation).

