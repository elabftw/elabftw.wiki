This guide assumes you want to install eLabFTW locally for your personnal used (not shared with other team members).

# Git install
We need git to get the files and keep the installation updated. You have several ways to install git on Mac OS X :
* The recommanded way : [Git installers for OS X](https://code.google.com/p/git-osx-installer/downloads/list?can=3&q=&sort=-uploaded&colspec=Filename+Summary+Uploaded+Size+DownloadCount) Works for 10.6, 10.7 and 10.8
* _via_ [MacPorts](https://www.google.fr/search?q=install+git+macports)
* _via_ [Fink](https://www.google.fr/search?q=install+git+fink)
* _via_ [Homebrew](https://www.google.fr/search?q=homebrew+install+git)

# MAMP install
* Download and install [MAMP](http://www.mamp.info/en/index.html).
* Start it.

# PHP Part
Open your terminal (Applications > Utilities > Terminal) and enter these commands (without the '$'):
~~~ sh
$ cd /Applications/MAMP/htdocs
$ git clone https://github.com/NicolasCARPi/elabftw.git
~~~
(this will create a folder `elabftw`)
If you cannot connect, try exporting your proxy settings in your shell.
If you get a «Command not found», install [git](http://git-scm.com/).

# SQL Part
With MAMP comes phpmyadmin. We will use this interface to do this part easily.

* Go to http://localhost:8888/MAMP and click on the PhpMyAdmin tab.
* Click on the `privileges` tab
* Click «Add a new user»
* Do like shown here :

![create user](http://i.imgur.com/DHWHN1N.png)

![create db](http://i.imgur.com/U4ydnCB.png)

Store this password somewhere, you will need it a second time (db_password in `admin/config.ini`).
* Click Go
* On the menu on the left, select the newly created database `elabftw`
* Click the Import tab
* Select the file /Applications/MAMP/htdocs/elabftw/install/elabftw.sql
* Click Go

That's it for the SQL part \o/

# Configuration
* Open the folder /Applications/MAMP/htdocs/elabftw/admin
* Copy the file `config.ini-EXAMPLE` and rename it `config.ini`
* Open it in your favorite text editor and edit it.
* Browse to : http://localhost:8888/elabftw/install and follow onscreen instructions.

ENJOY ! and thanks for choosing eLabFTW, please [give me feedback](https://github.com/NicolasCARPi/elabftw/issues/new).
