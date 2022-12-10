# Backend server Setup:

  Uncomplicated Firewall (ufw) updated to accept 80/tcp and 443/tcp traffic
 
  * Using Apache2 on Linux (tested on Ubuntu version)
  * MyPhpAdmin - for GUI interfaces to MySQL database
  * MySQL - database to house login accounts, logins, game statistics
  * SSL keys generated with OpenSSL - stored in /etc/apache2/certs
      * isascrabble.crt
      * isascrabble.key
 

  Apache2 configured to redirect HTTP traffic (port 80) to HTTPS (port 443). 
    Added following to end of /etc/apache2/apache2.conf
        <Directory /var/www/html>
            AllowOverride ALL
        </Directory>
  
    Include following in /etc/apache2/sites-enabled/000-default.conf
        <VirtualHost *:443>
            ServerAdmin admin@testdomain.info
            DocumentRoot /var/www/html
            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
            SSLEngine on
            SSLCertificateFile /etc/apache2/certs/isascrabble.crt
            SSLCertificateKeyFile /etc/apache2/certs/isascrabble.key
        </VirtualHost>
        
    Include in /etc/apache2/sites-enabled/<domain>.conf  and /etc/apache2/sites-available/<domain>.conf
        <VirtualHost *:80>
            RewriteEngine on
            RewriteCond %{HTTPS} !=on
            RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R=301,L]
        </VirtualHost>
        
 * Enable sites-available with configurations noted above
      * sudo a2ensite ISA681project.conf
      * reload apache server
           * sudo systemctl reload apache2
