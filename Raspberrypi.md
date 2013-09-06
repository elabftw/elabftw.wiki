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
Plug the SD card in your computer and **unmount it**. To unmount :
* Mac : click the eject arrow in the finder
* GNU/Linux : sudo umount /dev/mm****

Now we will copy the image onto the SD card :
* Mac : open a Terminal window (use Quickfind to find Terminal, it is usually in /Applications/Utilities)

Now use this command :
