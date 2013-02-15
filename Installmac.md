This guide assumes you want to install eLabFTW locally for your personnal used (not shared with other team members).

# MAMP install
Download and install [MAMP](http://www.mamp.info/en/index.html).
Start the MAMP Apache + Mysql servers.

# PHP Part
Open your terminal (Applications > Utilities > Terminal)
And enter these commands :
~~~ sh
$ cd /Applications/MAMP/htdocs
$ git clone https://github.com/NicolasCARPi/elabftw.git
~~~
(this will create a folder `elabftw`)
If you cannot connect, try exporting your proxy settings in your shell.
If you get a «Command not found», install [git](http://git-scm.com/).

# SQL Part
With MAMP comes phpmyadmin. We will use this interface to do this part easily.

* Go to http://localhost:8080/MAMP and click on the PhpMyAdmin tab.
* Login with root/root
* Click on the `privileges` tab
* Click «Add a new user»

Store it somewhere, you will need it a second time.
