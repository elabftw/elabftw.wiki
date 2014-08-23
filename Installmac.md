This guide assumes you want to install eLabFTW locally for your personnal use (not shared with other team members). As eLabFTW is designed with a client <=> server architecture in mind, we'll need to install a server on your computer. Don't worry though, it's easy :)

# Installing GIT

We need git to get the files and keep the installation updated. Depending on your OS version (10.6, 10.7, etc…) you might not want to take the latest version. For 10.6 (snow leopard) you should take [version 1.7.12.3](https://code.google.com/p/git-osx-installer/downloads/detail?name=git-1.7.12.3-intel-universal-snow-leopard.dmg). You have several ways to install git on Mac OS X :
* The recommanded way : [Git installers for OS X](http://sourceforge.net/projects/git-osx-installer/files/git-1.9.0-intel-universal-snow-leopard.dmg/download) Works for 10.7, 10.8 and 10.9
* _via_ [MacPorts](https://www.google.fr/search?q=install+git+macports)
* _via_ [Fink](https://www.google.fr/search?q=install+git+fink)
* _via_ [Homebrew](https://www.google.fr/search?q=homebrew+install+git)

# Installing a server
## Install XAMPP
Download '''XAMPP for OS X''' on [this page](http://www.apachefriends.org/download.html). Take the latest version (1.8.3 with php 5.5.9 at the time of writing).

Now that it's downloaded, double click it and open the installer. You can untick the XAMPP Developer Files and Learn more about Bitnami checkboxes.

Once it's installed, you let it start XAMPP. On the application manager (/Applications/XAMPP/manager-osx.app) :
* Go to the tab '''Manage Servers'''
* Select MySQL Database
* Click Start

Test that everything is working by going to [https://localhost](https://localhost). You should see a warning that the certificate is not signed and cannot be trusted, which is normal.

# Get latest stable version via git :
Open the application Terminal (in /Applications/Utilities) and enter these commands :

~~~ sh
cd /Applications/XAMPP/htdocs
git clone --depth 1 https://github.com/NicolasCARPi/elabftw.git
~~~
(this will create a folder `elabftw`)

If you cannot connect, try exporting your proxy settings in your shell like so :
~~~ sh
export https_proxy="proxy.example.com:3128"
~~~
If you still cannot connect, tell git your proxy :
~~~ sh
git config --global http.proxy http://proxy.example.com:8080
~~~
If you can't install git or don't manage to get the files, you can [download a zip archive](https://github.com/NicolasCARPi/elabftw/archive/master.zip). But it's better to use git, it will allow easier updates.

### Fixing stuff to avoid future errors :
~~~sh
cd elabftw
mkdir -p uploads/{export,tmp}
chmod -R 777 .
~~~

# SQL Part
With XAMPP comes phpmyadmin. We will use this interface to do this part easily.

* Go to [https://localhost/phpmyadmin](https://localhost/phpmyadmin)
* Click on the Databases tab (1)
* Create a database named `elabftw` (2 and 3)
* Click on the database on the right (4)
![phpmyadminXAMPP](http://i.imgur.com/WtNgQeR.png)
* Click the Import tab
* Browse to /Applications/XAMPP/htdocs/elabftw/install/elabftw.sql
* Click Go

That's it for the SQL part \o/

# Final step
* Browse to : [https://localhost/elabftw/install](https://localhost/elabftw/install) and follow onscreen instructions. **There is no password for the mysql user root.** So put root as mysql username and click Test Mysql connection.

ENJOY ! and thanks for choosing eLabFTW, please [give me feedback](https://github.com/NicolasCARPi/elabftw/issues/new).

# Updating
To update, open the Terminal and do :

~~~sh
cd /Applications/XAMPP/htdocs/elabftw
git pull
php update.php
~~~

You should update often as new features and bugfixes are added every almost every week !