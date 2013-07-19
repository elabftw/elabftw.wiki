Everything is described in the [README](https://github.com/NicolasCARPi/elabftw/blob/master/README.md) file.

However, if you still have troubles having everything running properly, read ahead.
##  Failed creating _uploads/_ directory :

If eLabFTW couldn't create an _uploads_ folder, that's because the httpd user (www-data on Debian/Ubuntu) didn't have the necessary rights. To fix it do this in the terminal :

~~~ sh
$ cd /path/to/elabftw
$ mkdir -p uploads/{export,tmp}
$ chmod -R 777 uploads
~~~

## I'm uploading a file but it doesn't appear
If you're under MAMP, check the file `/Applications/MAMP/logs/php_error.log`. If you see :

`PHP Fatal error : Allowed memory size of 33554432 bytes exhausted...`

It means that it ran out of memory trying to make a thumbnail of your uploaded image. To fix that edit the file php.ini, search for `memory_limit` and change 8M in 128M or more.

## Problem with the config file

You need to copy the file admin/config-example.ini to admin/config.ini and edit it.

## I can't export my (numerous) experiments in zip, I get an error 500.

This is because the script might take too long to execute and php is cutting it.
To solve this, edit the file /etc/php5/apache2/php.ini and increase the value of max_execution_time and max_input_time.
Then restart your server :
`$ sudo service apache2 restart`

## I don't see any thumbnails on the uploaded images

That's because the gd extension of php isn't activated (deactivated by default on ArchLinux server)
You need to uncomment ;extension=gd.so in /etc/php.ini f and install the package php-gd.

## I can't upload big files
Use a recent browser, like Firefox or Chrome. 

## You need to install curl extension for php
To install it under ubuntu/debian : sudo apt-get install php5-curl.

## Proxy setting not present

You need to add the line `proxy = ` in your admin/config.ini file, just below the `debug = off` line. You can look at the file `admin/config.ini-EXAMPLE` to see how it's done.
If you are behind a proxy add something like : `proxy = proxy.company.com:3128`, if not, just add `proxy = `. This will allow eLabFTW to check for updates.


## Couldn't connect to github to check for updates
This probably means your proxy setting isn't good. Check in admin/config.ini file for the `proxy = ` line and complete it.

Example : `proxy = proxy.company.com:3128`

Example 2 : `proxy = www-cache:3128`
