These instructions are for the installation and initial setup of GrapheneAPIGateway on a "vanilla" [RHEL 8](https://developers.redhat.com/rhel8/) (beta) Linux Server.

### <a name="packages"></a>Install All Supporting Packages
These include PHP (and extensions), MySQL Server, PHP/MySQL, Apache<br>
```shell
sudo dnf install php.x86_64 php-json.x86_64 php-mbstring.x86_64 php-xml.x86_64 mysql-server.x86_64 php-mysqlnd.x86_64 httpd.x86_64
```

### <a name="composer"></a>Install Composer
[Follow the steps here to install composer](https://getcomposer.org/download/)<br>
Note: At the conclusion of this step, it is assumed that the "composer" command is available within your PATH and has been remapped from "composer.phar".  You can likely achieve this by executing the following command after a standard composer install:<br>
`sudo cp composer.phar /usr/local/bin/composer`

### <a name="git"></a>Clone the Git Repository
```shell
cd /var/www
sudo git clone https://github.com/EscherLabs/GrapheneAPIGateway.git
```

### <a name="dependencies"></a>Install Dependencies with Composer
```shell
cd /var/www/GrapheneAPIGateway
sudo composer install
```

### <a name="dependencies"></a>Artisan Install
Run this command as many times as is necessary to setup Graphene (and create the new '.env' file)
```shell
php artisan install
```
# Only do this stuff if you are installing the app on a local machine
### Serve Application
```shell
php -S localhost:8000 -t public
```

# Ignore All the stuff below unless you're using an actual webserver
### <a name="apache"></a>Create the Apache VHost for Graphene
Create the following file with your favorite text editor: `/etc/httpd/conf.d/graphene.conf`<br>
```apache
<VirtualHost *:80>
     DocumentRoot /var/www/GrapheneAPIGateway/public
     UserDir disable
     CustomLog logs/graphene_access_log combined
     ErrorLog logs/graphene_error_log
     <Directory /var/www/GrapheneAPIGateway/public>
         AllowOverride All
     </Directory>
</VirtualHost>
```
Note: If you have set up a DNS Record which points back to this server/server IP and/or this server will host multiple websites, now is a good time to add a `ServerName my.server.com` directive to the graphene.conf file.

### <a name="services"></a>Start Relevant Services (mysqld/httpd)
```shell
sudo service mysqld start
sudo apachectl restart
```

### You're Finished!
You're all set.  If you wish to make changes to the apache server (enable HTTPS/etc) you can do so by modifying the `/etc/httpd/conf.d/graphene.conf` file.  All other configurations (`/etc/php.ini`,etc) follow standard linux systems administration processes and are not documented here.  

### Optional Additional Configurations
Configure mysql and httpd to start at boot:
```shell
sudo systemctl enable mysqld
sudo systemctl enable httpd
```