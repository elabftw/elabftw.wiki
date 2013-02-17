Welcome to the Windows install of eLabFTW :)

# Install git

* [git installer direct link](http://git-scm.com/download/win)

# Install xampp

* [xampp installer direct link](http://www.apachefriends.org/download.php?xampp-win32-1.8.1-VC9-installer.exe)
Start control panel and the end of the install. Start Apache and Mysql.

# Install elabftw
On the XAMPP configuration panel, click on Shell.
Type
~~~ sh
$ cd htdocs
~~~
## Export the proxy if needed :
~~~ sh
set HTTPS_PROXY=proxy.address.com:3128
~~~
## Get the files
~~~
git clone https://github.com/NicolasCARPi/elabftw.git
~~~

# SQL Part
With XAMPP comes phpmyadmin. We will use this interface to do this part easily.

* Go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
* Click on the `privileges` tab
* Click «Add a new user»
* Do like shown here :

![create user](http://i.imgur.com/DHWHN1N.png)

![create db](http://i.imgur.com/U4ydnCB.png)

Store this password somewhere, you will need it a second time (db_password in `admin/config.ini`).
* Click Go
* On the menu on the left, select the newly created database `elabftw`
* Click the Import tab
* Select the file C:\xampp\htdocs\elabftw\install\elabftw.sql
* Click Go

# Copying the config file
~~~ sh
copy admin\config-example.ini admin\config.ini
~~~

# Editing the config file
Use Notepadd++ or Textedit or any text editor.