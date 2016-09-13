Welcome to the Ryuretic RAP wiki!

Ryuretic is a modular, domain specific, programming language designed to augment the RYU controller platform with additional abstraction making it easier for network operators to design and implement network applications. The primary objects used in Ryuretic consist of the packet (pkt), match fields (fields), and desired operations or actions (ops). All events in Ryuretic are converted into a pkt object. From this object, users can extract desired header fields for evaluation (e.g., pkt['srcip'], pkt['inport'], pkt['srcmac'], pkt['dstmac'], etc.). Users can then match on specific packet characteristics, which they can indicate in the fields object. Along with the fields object, users must also include what action they want to perform (e.g., drop, mirror, redirect, fwd, craft) within the ops object. Together, fields and ops provide the Ryuretic backend with the information it needs to handle current and future packets. 

In order to duplicate this research, the following applications must be installed to the SDN Hub VM: 

**Install**: gedit, idle, lighttpd, nmap, python_scapy, netifaces, php5-cgi
Install: netifaces (sudo pip install netifaces)

sudo apt-get install lighttpd   

 
    $ sudo pip install netifaces 
    ...    
    Successfully installed netifaces    
    Cleaning up...    

    $ sudo apt-get install php5-cgi    
    Creating config file /etc/php5/mods-available/pdo.ini with new version
    php5_invoke: Enable module pdo for cgi SAPI
    
    Creating config file /etc/php5/mods-available/opcache.ini with new version
    php5_invoke: Enable module opcache for cgi SAPI
    Setting up php5-cgi (5.5.9+dfsg-1ubuntu4.17) ...
    update-alternatives: using /usr/bin/php5-cgi to provide /usr/bin/php-cgi (php-cgi) in auto mode
    update-alternatives: using /usr/lib/cgi-bin/php5 to provide /usr/lib/cgi-bin/php (php-cgi-bin) in auto mode
    
    Creating config file /etc/php5/cgi/php.ini with new version
    php5_invoke pdo: already enabled for cgi SAPI
    php5_invoke opcache: already enabled for cgi SAPI
    Setting up php5-json (1.3.2-2build1) ...
    php5_invoke: Enable module json for cgi SAPI



    ubuntu@sdnhubvm:~[14:32] (master)$ sudo lighty-enable-mod fastcgi    
    Enabling fastcgi: ok    
    Run /etc/init.d/lighttpd force-reload to enable changes    
    
    ubuntu@sdnhubvm:~[14:46] (master)$ sudo lighty-enable-mod fastcgi-php    
    Enabling fastcgi-php: ok    
    Run /etc/init.d/lighttpd force-reload to enable changes    

    ubuntu@sdnhubvm:~[14:48] (master)$ sudo service lighttpd force-reload    
     * Reloading web server configuration lighttpd    

Verify that the lighttpd.conf file mirrors the following: [/etc/lighttpd/lighttpd.conf](https://github.com/Ryuretic/RAP/wiki/Lighttpd.conf-file).  

Then configure it for SSL: 

First create the openssl cert lighttpd.pem

    $ cd /etc/lighttpd/
    $ sudo mkdir certs
    $ sudo openssl req -new -x509 -keyout lighttpd.pem -out lighttpd.pem -days 365 -nodes

    $ Country Name (2 letter code) [AU]:us
    $ State or Province Name (full name) [Some-State]:GA
    $ Locality Name (eg, city) []:Marietta
    $ Organization Name (eg, company) [Internet Widgits Pty Ltd]:Ryuretic
    $ Organizational Unit Name (eg, section) []:'.'
    $ Common Name (e.g. server FQDN or YOUR name) []:TrustedAgent
    $ Email Address []:ryuretic1@gmail.com

    $ sudo chmod 400 lighttpd.pem

Then edit /etc/lighttpd/lighttpd.conf and add:

    $SERVER["socket"] == ":443" {
      ssl.engine = "enable" 
      ssl.pemfile = "/etc/lighttpd/certs/lighttpd.pem" 
    }

Copy the contents of the linked file to [/var/www/index.php.](https://github.com/Ryuretic/RAP/wiki/Index.php)

Create a directory for CGI files:

    $ cd /var/www/
    $ sudo mkdir cgi-bin
    $ cd cgi-bin    

In new directory:    
    $ sudo touch process_data.py    

Copy the contents of [process_data.py.](https://github.com/Ryuretic/RAP/wiki/Process_data.py)



(This page is still being developed)


