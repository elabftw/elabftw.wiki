This guide assumes you want to install eLabFTW locally for your personnal use (not shared with other team members).

# Git install
We need git to get the files and keep the installation updated. You have several ways to install git on Mac OS X :
* The recommanded way : [Git installers for OS X](http://sourceforge.net/projects/git-osx-installer/files/git-1.9.0-intel-universal-snow-leopard.dmg/download) Works for 10.6, 10.7, 10.8 and 10.9
* _via_ [MacPorts](https://www.google.fr/search?q=install+git+macports)
* _via_ [Fink](https://www.google.fr/search?q=install+git+fink)
* _via_ [Homebrew](https://www.google.fr/search?q=homebrew+install+git)

# MAMP (Macintosh Apache Mysql Php)
## Install 
Download and install [MAMP](http://www.mamp.info/en/index.html). Don't take MAMP Pro.

## Enable SSL (HTTPS)
We need to create a self-signed certificate to be able to use HTTPS.
Open your terminal (in /Applications/Utilities) and copy paste this :

### Generate a private key
~~~sh
openssl genrsa -des3 -out server.key 1024
~~~

Enter a simple password here (we will remove it afterwards).

### Generate Certificate Signing Request (CSR)
~~~sh
openssl req -new -key server.key -out server.csr
~~~

Enter the password you just used.
You don't really care about answering the questions.
Don't put password in the end.

### Generate the certificate
~~~sh
openssl x509 -req -days 9999 -in server.csr -signkey server.key -out server.crt
~~~
Enter the password you used at the beginning.

### Remove password from the server key
~~~sh
cp server.key server.tmp
openssl rsa -in server.tmp -out server.key
rm server.tmp
~~~

### Move the files to the right place

~~~sh
mkdir /Applications/MAMP/conf/ssl
mv server.crt /Applications/MAMP/conf/ssl
mv server.key /Applications/MAMP/conf/ssl
~~~

### Get a new ssl configuration file
Download [this file](https://raw.github.com/NicolasCARPi/elabftw/master/install/httpd-ssl.conf) and save it to /Applications/MAMP/conf/apache/extra/httpd-ssl.conf.

### Tell Apache to use this file 
Edit the file located in `/Applications/MAMP/conf/apache/httpd.conf`. Use Textedit, it's just a text file.
Uncomment the line `Include /Applications/MAMP/conf/apache/extra/httpd-ssl.conf` (remove the #; the line is located near the end of the file).

## Start MAMP
Open the MAMP application and start the servers. If both are green, it's good. Otherwise check the log files (in `/Applications/MAMP/log`).

Test that everything is working by going to https://localhost:9999/MAMP. You should see a warning that the certificate is not signed and cannot be trusted, which is expected because we just created it ;)

# Get latest stable version via git :
Open the application Terminal and enter these commands :

~~~ sh
cd /Applications/MAMP/htdocs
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

# SQL Part
With MAMP comes phpmyadmin. We will use this interface to do this part easily.

* Go to [http://localhost:8888/MAMP](http://localhost:8888/MAMP)
* Click on the PhpMyAdmin tab
* Click on the `Users` tab
* Click «Add user»
* Do like shown here :

![create user](http://i.imgur.com/DHWHN1N.png)

![create db](http://i.imgur.com/U4ydnCB.png)

Store this password somewhere, you will need it a second time during the install.
* Click Go
* On the menu on the left, select the newly created database `elabftw`
* Click the Import tab
* Select the file /Applications/MAMP/htdocs/elabftw/install/elabftw.sql
* Click Go

That's it for the SQL part \o/

# Final step
* Browse to : [https://localhost:9999/elabftw/install](https://localhost:9999/elabftw/install) and follow onscreen instructions.

ENJOY ! and thanks for choosing eLabFTW, please [give me feedback](https://github.com/NicolasCARPi/elabftw/issues/new).

# Updating
To update, you would normally do :

~~~sh
cd /Applications/MAMP/htdocs/elabftw
git pull
php update.php
~~~

But with MAMP the `php` command will use the php from Mac OS X and you'll get an error like :

~~~sh
Warning: PDO::__construct(): [2002] No such file or directory (trying to
   connect via [1]unix:///var/mysql/mysql.sock) in
   /Applications/MAMP/htdocs/elabftw/inc/connect.php on line 34
   Error : SQLSTATE[HY000] [2002] No such file or
   directory
~~~

So you need to call the php from MAMP like this :

~~~sh
/Applications/MAMP/bin/php/php5.3.6/bin/php update.php
~~~

It might not be php5.3.6 so use Tab for autocompletion of folders names ;)