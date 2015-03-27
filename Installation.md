#Dependencies 

Mdid was built using Django 1.2.3 (outdated but required at the moment)
Vic-Mdid has been fixed to use Apache 2.4 and Python 2.7

***
#Installing

To install Vic-Mdid, install Python 2.7, Apache 2.4 and Java via your preferred method
install mod_wsgi and enable it in Apache. 

Clone the repository to whatever folder you want it to live in and enable the site in Apache.
A basic configuration for Vic-Mdid should look like:

    <VirtualHost *:80>
        ServerAdmin webmaster@vic-did.ac.nz
        ServerName vic-did.ac.nz
        ServerAlias *.vic-did.ac.nz

        WSGIScriptAlias / /your/vic/location/apache/mdid_wsgi.py

        Alias /mdid/static/ /your/vic/location/rooibos/static/

        <Directory />
            Require all granted
        </Directory>
        <Location "/static/">
            `Options -Indexes
        </Location>
    </VirtualHost>

***
#Configuring Vic-Mdid

To properly run Vic-Mdid you need to configure some aspects of it, such as the location of the database for 
images, among other things. These things are configured via the "rooibos/settings_local.py" file
Here you must configure the Database Engine (ie: the database type you will be using to store the information)

For an example of the settings_local.py file, see the relevant page