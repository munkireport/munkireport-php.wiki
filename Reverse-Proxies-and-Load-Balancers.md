A great option for running MunkiReport securely is to use a reverse proxy (sometimes also called a load balancer). This is especially useful if you're running MunkiReport in Docker - you can run the reverse proxy in Docker, too. Many reverse proxies will even handle obtaining and renewing a free TLS certificate from Let's Encrypt, allowing you to secure multiple services using the same certificate.

Here are a few options that are suggested by the community:

* [SWAG](https://docs.linuxserver.io/general/swag)
* [Nginx Proxy Manager](https://nginxproxymanager.com)
* [Caddy](https://caddyserver.com)
* [Traefik](https://github.com/traefik/traefik)

## Reverse Proxy Configs

To help you get started, here are some reverse proxy configs specifically for MunkiReport:

### SWAG

`munkireport.subdomain.conf`

```
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name munkireport.*;

    include /config/nginx/ssl.conf;

    client_max_body_size 0;

    location / {

        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app munkireport;
        set $upstream_port 80;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;

    }


}
```