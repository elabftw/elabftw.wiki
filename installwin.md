Welcome to the Windows install of eLabFTW :)

# Install git

* [git installer direct link](http://git-scm.com/download/win)

# Install xampp

* [xampp installer direct link](http://www.apachefriends.org/download.php?xampp-win32-1.8.1-VC9-installer.exe)

Start control panel and the end of the install.

# Autostart after boot
On the XAMPP control panel, click on the red cross in the `Service` column for Apache and MySQL. This will allow autostarting them after booting Windows.

# Install elabftw
On the XAMPP control panel, click on Shell.
Type
~~~ sh
cd htdocs
~~~
## Export the proxy if needed :
~~~ sh
set HTTPS_PROXY=proxy.address.com:3128
~~~
## Get the files
~~~
git clone https://github.com/NicolasCARPi/elabftw.git
~~~
You can now close the shell.

## Editing the config file
* Click on `Explorer` on the XAMPP control panel.
* Go to `htdocs\elabftw\admin`
* Copy the file `config.php-EXAMPLE` to `config.php`.
* Right click `config.ini` and select Edit
* Change the default values of the config file


## Enable SSL, configure upload size and tell php to shut up
* On the XAMPP control panel, click on `Config` (Apache line) and `PHP (php.ini)` (or edit C:\xampp\php\php.ini)
* Find the line `error_reporting =  E_ALL | E_STRICT` and replace it with 
`error_reporting =  E_ALL & ~E_NOTICE`
* Find the line `;extension=php_openssl.dll` and remove the `;`
* Find the line containing `upload_max_filesize` and change its value if you want to allow bigger files to be uploaded.
* Save and close
* Start Apache and MySQL via the xampp control panel.


## SQL Part
With XAMPP comes phpmyadmin. We will use this interface to do this part easily.

* Go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin)

### 1) create a user `elabftw` with all rights on the database `elabftw`
Click Users, and Add user.

Do like this :

![phpmyadmin add user](http://i.imgur.com/kE1gtT1.png)

### 2) import the database structure :
* Select the database `elabftw` you just created on the menu on the left
* Click the Import tab
* Select the file C:\xampp\htdocs\elabftw\install\elabftw.sql
* Click Go

# Final step
Finally, point your browser to the [install folder](http://localhost/elabftw/install) (install/) and read onscreen instructions.

# Updating
To update, click on Shell in XAMPP control panel and do :
~~~ sh
cd htdocs\elabftw
git pull
php update.php
~~~

# Bonus stage
* It's a good idea to use a php optimizer to increase speed. I recommand installing XCache.
* You can show a TODOlist by pressing 't'.
* You can duplicate an experiment in one click.
* You can export in a .zip, a .pdf or a spreadsheet.
* You can share an experiment by just sending the URL of the page to someone else.


~Thank you for using eLabFTW :)

http://www.elabftw.net

\o/
