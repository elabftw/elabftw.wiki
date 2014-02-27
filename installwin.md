Welcome to the Windows install of eLabFTW :)

# Install git

* [git installer direct link](http://git-scm.com/download/win)

Be sure to select  ***Run git from the Windows Command Prompt***, or you will have to add git to your PATH manually.

# Install xampp

* [xampp installer direct link](http://www.apachefriends.org/download.php?xampp-win32-1.8.1-VC9-installer.exe)

On the select components screen, select :
* Apache
* MySQL
* phpMyAdmin

Install it to C:\xampp (this is the default location).

Untick the Learn more about Bitnami checkbox.

Start control panel and the end of the install.

# Autostart after boot
On the XAMPP control panel, click on the red cross in the `Service` column for Apache and MySQL. This will allow autostarting them after booting Windows.

# Configure XAMPP with HTTPS.
eLabFTW needs to run in HTTPS. I know it doesn't make a difference for you as you are trying to run it locally, but remember this software is designed to be installed on a server ;)

So we need to enable HTTPS in Xampp. Maybe if I have time I'll do a howto. For now you'll have to follow an external one : http://robsnotebook.com/xampp-ssl-encrypt-passwords

Make sure you can access https://localhost.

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
If you get something like :
`git is not recognized as an internal or external command, operable program or batch file`.
It's because the `git` binary is not in your PATH (it means Windows can't find it).
So you need to :
* Right-Click on My Computer
* Click Advanced System Settings link from the left side column
* Click Environment Variables in the bottom of the window
* Then under System Variables look for the path variable and click edit
* Add the pwd to git’s bin and cmd at the end of the string like this:

~~~sh
;C:\Program Files (x86)\Git\bin;C:\Program Files (x86)\Git\cmd
~~~

You can now close the shell.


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
