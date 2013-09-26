eLabFTW is designed to be as secure as possible. But if you want to be sure that an attacker will have a hard time accessing your data, follow these advices. This guide is aimed at experienced sysadmin. You might break everything if you do something wrong, so be sure to understand what you do and make backups of the config files you edit !


Before we begin, you should keep in mind that every informatic system can be broken, even the most secure ones. **No informatic system is free from being cracked.**

That being said, a lot can be done to make it very difficult for someone to crack your server.

# Apache configurations
Open the apache config file (can be `/etc/apache2/httpd.conf`, or `/etc/apache2/apache.conf`, `/usr/local/etc/apache2/httpd.conf`, …).

## Do not display informations on Apache version and OS
By default, the web server will send Apache and php version numbers. We don't want an attacker to know this. Find the line with `ServerTokens` and set it to `Prod`

~~~sh
ServerTokens Prod
~~~

## Enable SSL (HTTPS)
https://httpd.apache.org/docs/current/ssl/ssl_howto.html

## Want more ?
Google "secure apache".


# PHP configurations
Open the php config file (can be `/etc/php/php.ini`).

## Add httpOnly flag to the cookie
This makes the cookie inaccessible to browser scripting languages such as JavaScript

~~~sh
session.cookie_httponly = true
~~~
