Everything is described in the [README](https://github.com/NicolasCARPi/elabftw/blob/master/README.md) file.

However, if you still have troubles having everything running properly, read ahead.
##  Problem with the _uploads_ folder :

If eLabFTW couldn't create an _uploads_ folder, that's because the httpd user (www-data on Debian/Ubuntu) didn't have the necessary rights.

On Archlinux, the user is called httpd.

The best is to give the owning rights to www-data to the _elabftw_ folder.
Here is the command for GNU/Linux :
`$ sudo chown -R www-data:www-data /path/to/elabftw`
Then visit again the _install/_ folder.

Or you can do it manually :

~~~ sh
$ mkdir -p /path/to/elabftw/uploads/{export,tmp}
$ chmod -R 777 /path/to/elabftw/uploads
~~~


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

## Manual intervention needed 
If you get this message : «You need to install curl extension for php», it means that the curl extension is not installed (obviously !).

To install it under ubuntu/debian : sudo apt-get install php5-curl.

Also :

You need to add the line `proxy = ` in your admin/config.ini file, just below the `debug = off` line. You can look at the file `admin/config.ini-EXAMPLE` to see how it's done.
If you are behind a proxy add something like : `proxy = proxy.company.com:3128`, if not, just add `proxy = `. This will allow eLabFTW to check for updates.



## Couldn't connect to github to check for updates
This probably means your proxy setting isn't good. Check in admin/config.ini file for the `proxy = ` line and complete it.

Example : `proxy = proxy.company.com:3128`

Example 2 : `proxy = www-cache:3128`
