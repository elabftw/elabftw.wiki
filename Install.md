Everything is described in the [README](https://github.com/NicolasCARPi/elabftw/blob/master/README.md) file.

However, if you still have troubles having everything running properly, read ahead.
##  Problem with the _uploads_ folder :

If eLabFTW couldn't create an _uploads_ folder, that's because the httpd user (www-data on Debian/Ubuntu) didn't have the necessary rights.

On Archlinux, the user is called httpd.

The best is to give the owning rights to www-data to the _elabftw_ folder.
Here is the command for GNU/Linux :
`$ sudo chown -R www-data:www-data /path/to/elabftw`
Then visit again the _install/_ folder.


## Problem with the config file

You need to copy the file admin/config-example.ini to admin/config.ini and edit it.




