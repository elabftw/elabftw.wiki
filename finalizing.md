# Setting up email
You need to provide a valid SMTP configuration for the app to be able to send emails. It is used for password reset and for telling an admin a new user needs validation.
Go to the Sysadmin panel (`elabftw/sysconfig.php`) and add the requested infos.

If you don't know what to do, register a new account on [Mandrill](http://www.mandrill.com) or [Mailgun](http://www.mailgun.com). These services will give you all you need (for free). :)

# Setting up the teams
The Sysadmin panel (`elabftw/sysconfig.php`) allows you to add another team to your install.

# Setting up timestamping
Since version 0.10.2 it is possible to timestamp an experiment with an [Universign](https://www.universign.eu/en/timestamp/) account. This timestamp of an experiment is «_certified RGS (French General Security Specifications) and compliant with European standard ETSI TS 102 023. These certifications imply that any document timestamped by our service constitutes strong legal proof_» (taken from Universign website).

Go to the Sysadmin panel (`elabftw/sysconfig.php`) and add a login (email address) and a password.

You will then be able to timestamp experiments.

# Using other languages
eLabFTW uses [gettext](https://en.wikipedia.org/wiki/Gettext) to translate text. This means that you need to have the associated locales on the server.
To see what locale you have : 

~~~
locale -a
~~~

To add a locale, edit the file `/etc/locale.gen` and uncomment (remove the #) the locales you want.
See [this page](https://github.com/NicolasCARPi/elabftw/wiki/Contributing#languages-100-translated) to see a list of languages supported by eLabFTW.
Then do 

~~~
sudo locale-gen
~~~

# Setting up backup
See [the backup page](https://github.com/NicolasCARPi/elabftw/wiki/backup).