### Upgrading PHP for Server.app on macOS
Munkireport-php v3 requires PHP 7.0 or newer. To make existing installations of munkireport-php hosted by Server.app's web server compatible requires upgrading the version of PHP used by Server.app's web server.

First, check out [https://php-osx.liip.ch](https://php-osx.liip.ch) for information on upgrading PHP to evaluate if this method is right for your environment. 

**Upgrade Process**

1. Install the latest stable version of PHP found at [https://php-osx.liip.ch](https://php-osx.liip.ch)
	```
    sudo curl -s https://php-osx.liip.ch/install.sh | bash -s 7.1
    ```
2. Edit `/Library/Server/Web/Config/apache2/httpd_server_app.conf`
	* Comment out the default php5 module
    ```
    #LoadModule php5_module libexec/apache2/libphp5.so
    ```
    * Add a path to include a custom import for PHP 7
    ```
    # Updated php module settings
    Include /private/etc/apache2/custom/php7-include.conf
	```
3. Create the file (and directory if necessary) `/etc/apache2/custom/php7-include.conf` with the contents
	```
    LoadModule php7_module /usr/local/php5/libphp7.so
        
    <IfModule php7_module>
        AddType application/x-httpd-php .php
        AddType application/x-httpd-php-source .phps
        <IfModule dir_module>
            DirectoryIndex index.html index.php
        </IfModule>
    </IfModule>
	```
4. Restart the Server.app httpd process
	```
    sudo launchctl stop com.apple.server.httpd
	sudo launchctl start com.apple.server.httpd
    ```

Once that is done visit the System Status menu in munkireport. You should now see the updated version the PHP section.


**System Environment PATH Update**

By default, the version of php that was just installed is not accessible via cli by calling `php`.  The old version that ships with macOS is still referenced if you don't specify the full path.  

To change that behavior you can add the path `/usr/local/php5/bin` to your ~/.bash_profile.  
```
e.g. PATH=/usr/local/php5/bin:$PATH
```