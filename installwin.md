**As of May 2015 I am no longer supporting local installations on the Windows operating system. Windows is a proprietary piece of shit of a software. It is just a PITA to make sure elabftw works with Windows. And as I'm building free software, I have no interest or will to continue spending time on Windows. Anyway, elabftw is a server software, and a server runs free software, or it can burn, I don't care.**

Remember, elabftw can be accessed from a windows computer through any browser, but it has to be installed on a real OS.

**That being said, I'm leaving the instructions here in case you are willing to put your hands under the hood to make elab run locally on windows.**



# Install git

* [Get lastest version of git](http://git-scm.com/download/win)

Be sure to select  ***Run git from the Windows Command Prompt***, or you will have to add git to your PATH manually.

# Install xampp

* [Take the latest XAMPP version](http://www.apachefriends.org/download.html)

On the select components screen, do like this :

![Apache,MySQL,php](http://i.imgur.com/wDzdttA.png)

Install it to C:\xampp (this is the default location).

Untick the Learn more about Bitnami checkbox.

Start control panel and the end of the install.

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
git clone --depth 1 https://github.com/NicolasCARPi/elabftw.git
~~~
If you get something like :
`git is not recognized as an internal or external command, operable program or batch file`.
It's because the `git` binary is not in your PATH (it means Windows can't find it, and it also means you didn't read properly the instructions given in the beginning).
So you need to :
* Right-Click on My Computer
* Click Advanced System Settings link from the left side column
* Click Environment Variables in the bottom of the window
* Then under System Variables look for the path variable and click edit
* Add the pwd to git’s bin and cmd at the end of the string like this:

~~~sh
;C:\Program Files (x86)\Git\bin;C:\Program Files (x86)\Git\cmd
~~~
You can also call it directly with the full path of the executable.

You can now close the shell.


* Start Apache and MySQL via the xampp control panel.


## SQL Part
With XAMPP comes phpmyadmin. We will use this interface to do this part easily.

* Go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin)

### Create a database `elabftw`
* Go in Databases tab and create a database `elabftw`

# Final step
Finally, point your browser to the [install folder](https://localhost/elabftw/install) and read onscreen instructions.

Use `root` as Username for accessing database, with no password.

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
