Everything is described in the [README](https://github.com/elabftw/elabftw/blob/master/README.md) file.

However, if you still have troubles having everything running properly, read ahead.

## Add the secret key
Starting from version 1.1.2 there is a secret key present in the config file. If you have restrictive permissions on it, the webserver won't be able to add it when you run the update.php script. To fix this issue, the simplest way is to : 

~~~
chmod a+w config.php
~~~

Then run the /update.php script again. And bring back good permissions afterwards : 

~~~
chmod 400 config.php
~~~

You might need to use sudo to achieve these commands.

Alternatively, you can add yourself the secret key (and IV in hexadecimal) into the file, see [the example](https://github.com/elabftw/elabftw/blob/master/doc/config.php-EXAMPLE).

## Switch to HTTPS
For security reasons, it is now mandatory to use eLabFTW entirely through SSL.
There are numerous documentation around the web to [enable SSL with Apache](https://httpd.apache.org/docs/current/ssl/ssl_howto.html). Here is a quick howto for Debian/Ubuntu/Raspbian users :

~~~sh
# Become root (you will avoid typing sudo each time)
$ sudo su -
# make sure you have openssl
-> apt-get update
-> apt-get install openssl
# go to the right directory
-> cd /etc/ssl/certs
# create a private key (you need to put a password on that)
-> openssl genrsa -des3 -out server.orig.key 2048
# now we remove the password on that key (so you have to type the password you just entered the step before)
-> openssl rsa -in server.orig.key -out server.key
# create the Certificate Signing Request
# DO NOT set a password here
-> openssl req -new -key server.key -out server.csr
# finally, the self signed certificate
-> openssl x509 -req -days 9999 -in server.csr -signkey server.key -out server.crt
# edit the ssl apache config file ($EDITOR can be nano, vim, emacs, etc…)
-> $EDITOR /etc/apache2/sites-available/default-ssl
# make sure SSLCertificateFile and SSLCertificateKeyFile point to the files you just created
# SSLCertificateFile /etc/ssl/certs/server.crt
# SSLCertificateKeyFile /etc/ssl/certs/server.key
# enable the SSL site
-> a2ensite default-ssl
# enable the SSL module
-> a2enmod ssl
# restart Apache
-> service apache2 restart
~~~

Now try to access your site with https instead of http. You will need to accept the self signed certificate.

If that doesn't work, [google your way out of it](https://www.google.fr/search?q=apache2+enable+ssl).


##  Failed creating _uploads/_ directory :

If eLabFTW couldn't create an _uploads_ folder, that's because the httpd user (www-data on Debian/Ubuntu) didn't have the necessary rights. To fix it you need to : 

1. Find what is the user/group of the web server. There is a good chance that it is www-data. But it might also be something else. To check it you can try something like : 

~~~
ps -ef | grep nginx
OR
ps -ef | grep apache
OR
ps -ef | grep httpd
~~~
What you want will be in the first column. Possible values are infinite, but it is generally www-data, http, httpdusr, or things like that.

Now that you know the user/group of the webserver, you can do that : (example is shown with www-data, but adapt to your need)

~~~ sh
cd /path/to/elabftw
mkdir -p uploads/{export,tmp}
chown -R www-data:www-data uploads
chmod -R 755 .
chmod 644 config.php
~~~

The last line is to keep your config file secure. It might fail because the file is not there yet. Finish the install and do it after then.

If you have problems updating (git pull is failing because of permissions), read more about GNU/Linux permissions and groups. For instance, you can add your user to the www-data group!

~~~
usermod -a -G www-data `whoami`
~~~


## The `openssl` extension is not loaded
First check that it is installed :

~~~sh
sudo apt-get install php5-openssl
~~~
Depending on your distribution you might need to enable this extension by editing your main php.ini file. It's probably located in `/etc/php/php.ini` or `/etc/php5/apache2/php.ini`. Uncomment the line `extension=openssl.so` (remove the ; at the beginning).

Now reload the Apache server :

~~~sh
sudo service apache2 reload
~~~

## The `gd` extension is not loaded
Read the paragraph above and replace `openssl` by `gd`. (or `gettext` if it's gettext you're missing, or `curl` (the package on Ubuntu is `php5-curl`)).


## I'm uploading a file but it doesn't appear
If you're under MAMP, check the file `/Applications/MAMP/logs/php_error.log`. If you see :

`PHP Fatal error : Allowed memory size of 33554432 bytes exhausted...`

It means that it ran out of memory trying to make a thumbnail of your uploaded image. To fix that edit the file php.ini, search for `memory_limit` and change 8M in 128M or more.

## I can't upload a file bigger than 2 Mb
Edit the file php.ini and change the value of upload_max_filesize to something bigger, example :

`upload_max_filesize = 128M`

It can also help to increase the varible max_input_vars : 

`max_input_vars=9999`
**Don't forget to remove the `;` at the beginning of the line !**

## Problem with the config file

You need to copy the file admin/config-example.php to admin/config.php and edit it.

## I can't export my (numerous) experiments in zip, I get an error 500.

This is because the script might take too long to execute and php is cutting it.
To solve this, edit the file /etc/php5/apache2/php.ini and increase the value of max_execution_time and max_input_time.
Then restart your server :
`sudo service apache2 restart`

## I don't see any thumbnails on the uploaded images
That's because the gd extension of php isn't activated (deactivated by default on ArchLinux server)
You need to uncomment ;extension=gd.so in /etc/php.ini and install the package php-gd.

## I can't upload big files
Use a recent browser, like Firefox or Chrome. 

## You need to install curl extension for php
To install it under ubuntu/debian : sudo apt-get install php5-curl.

## Couldn't connect to github to check for updates
This probably means your proxy setting isn't good. Check in the admin panel for the proxy setting and complete it.
