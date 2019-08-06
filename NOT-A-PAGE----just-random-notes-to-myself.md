The APP_KEY value is created during installation

In Graphene installation, copying the composer.phar file is fine, but sudo may not be able to find it because it is not part of the sudo "secure_path" variable.  Either edit the secure_path (sudo visudo) or use the full pathname to find composer: ``sudo /usr/local/bin/composer install``

