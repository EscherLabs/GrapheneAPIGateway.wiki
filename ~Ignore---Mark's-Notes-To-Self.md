The APP_KEY value is created during installation

In Graphene installation, copying the composer.phar file is fine, but sudo may not be able to find it because it is not part of the sudo "secure_path" variable.  Either edit the secure_path (sudo visudo) or use the full pathname to find composer: ``sudo /usr/local/bin/composer install``

In Graphene installation, ``sudo /usr/local/bin/composer install``, has a warning message: "Package phpunit/phpunit-moc-objects is abandoned, you should avoid using it.  No replacement was suggested.

In Graphene installation, I am going to not use ServerName for now.

After Graphene installation, running services mysqld and apachectl both seem OK but when I try to start a web browser on localhost, I get a permissions error.  This is entirely an SELinux thing, when php tries to write to the laravel.log file.  SELinux says /usr/sbin/php-fpm tries to write to the logs: `You need to change the label on 'logs'` `semanage fcontext -a -t httpd_sys_rw_content_t 'logs'` `restorecon -v 'logs'`

SELINUX IS ENABLED BY DEFAULT IN RHEL INSTALLATION, it appears!  To avoid dealing with this pain in the neck, I am going to simply disable SELinux security by editing the `/etc/selinux/config` file to set SELINUX to disabled (need to reboot server).  In order to avoid hang on startup I interrupted boot (press the "e" key) and edited the boot command starting with "linux" to add "selinux=0" at the end (that is, I edited the kernel command in grub).  Then just to be sure after boot completed I touched an autolabel file `sudo touch /.autorelabel` which some sources suggest, though this seems to have already been created for me.

RHEL 8 beta does not seem to install printing service by default.  After disabling SELinux, I ran `sudo yum install cups` and `sudo service cups start` (which redirected to `/bin/systemctl start cups.service`) followed by `sudo systemctl status cups.service` to make sure it was running.  

After CUPS service was running I used the Activities page (Gnome) to search for printer -- go to Settings > Printers.  Added a printer by IP address.  Set up a generic Postscript printer and that seemed to work well (physical Ricoh MP C3503) but setting up a Ricoh PDF printer did not seem to work as well (did not print test page, but did print an actual PDF file).