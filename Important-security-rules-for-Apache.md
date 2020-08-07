## To protect your database from public download you should denied access to db.sqlite folder.

### Example Apache `httpd` config
  `<Directory /your/webroot/munkireport/>`

      AllowOverride None
      Require all denied

  `</Directory>`

  `<Directory "/your/webroot/munkireport/public/">`

     Require all granted

  `</Directory>`

Better will be set permissions for db.sqlite - 644