### Hanging and not-closing http-connections

On OS X Server 5.0.15 (and before?) http connections aren't closed as mentionned here: [Digest authentication freezes Apache on OS X Server 5.0](http://blog.michael.kuron-germany.de/2015/11/digest-authentication-freezes-apache-on-os-x-server-5-0/)
The not very elegant solution is to edit
`/Library/Server/Web/Config/apache2/httpd_server_app.conf`
and comment-out this line:
`#LoadModule auth_digest_apple_module ${SERVER_INSTALL_PATH_PREFIX}/usr/libexec/apache2/mod_auth_digest_apple.so`
Hoping for a more elegant solution.

### OS Support

MunkiReport 2.X supports Mac OS X 10.6 – 10.11.x

### Warranty lookup fails

On Monday October 19, 2015, Apple added a captcha to their popular https://selfsolve.apple.com URL. This change has made several of the scripts we use within our environments for checking Applecare warranty info useless.

### Deleting machines

An admin can delete any machine with a specific URL.

2.4.3 and lower
https://munkireport.fqdn/index.php?/admin/delete_machine/SERIALNUMBER

2.5.0 and higher
https://munkireport.fqdn/index.php?/manager/delete_machine/SERIALNUMBER