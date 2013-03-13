This page shows you how to backup an existing elabftw installation.

There is basically two things to backup : the SQL database, and the `elabftw` folder (with your config file and your uploaded files).

# Backup SQL database
~~~ sh
$ mysqldump -u elabftw -p '<YOUR_SQL_PASSWORD> elabftw > elabftw.sql
~~~
If you don't remember your SQL password, look in the file `elabftw/admin/config.ini` !

# Backup the files
Juste copy the `elabftw` folder somewhere else.