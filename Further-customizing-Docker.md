## Overriding files in the Docker image

Sometimes, you might need to override files that are present in the Docker image. You can do this by adding a volume that overrides a specific file or directory that's present in the Docker image.

In the [example instructions](https://github.com/munkireport/munkireport-php/wiki/Docker), you created a volume like this:

```
        volumes:
            - /data/docker/munkireport/local:/var/munkireport/local:rw
```

To override a directory (or file!), you'd just provide your own replacement. For example:

```
        volumes:
            - /data/docker/munkireport/local:/var/munkireport/local:rw
            - /data/docker/munkireport/README.md:/var/munkireport/README.md:rw
```

In the above, you'd provide your own `README.md` file, and that would replace the one that's in the Docker image.

## Customizing PHP

### Please note: this is untested at the moment!
(Instructions mostly lifted from [this Stack Overflow answer](https://stackoverflow.com/a/58337046))

In other setups, you might be familiar with editing the `php.ini` file to increase the upload size, etc. With Docker, you can do that too, but it's slightly different. Instead of customizing your own `php.ini` file and overriding it (using the above instructions), it's recommended that you create a new file with your customizations, and link it as a volume:

```
        volumes:
            - /data/docker/munkireport/local:/var/munkireport/local:rw
            - /data/docker/munkireport/php_custom.ini:/usr/local/etc/php/conf.d/php_custom.ini:rw
```

You can use [PHP's official documentation](https://www.php.net/manual/en/ini.core.php) to determine what you can override. After creating and populating your file, restart your container:

`/usr/bin/docker restart munkireport`