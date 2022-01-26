# NGINX Configuration

## Server Config

Since NGINX takes and applies all the configuration files at the `/etc/nginx/conf.d/` directory, you can create `server.conf` under this directory. 

Our server configuration looks like this:
```conf
server {
  server_name example.com www.example.com;

  location /api {
    proxy_pass http://localhost:<backend-port>;
  }

  location / {
    proxy_pass http://localhost:<frontend-port>;
  }
}
```
To apply these configurations, please run `sudo systemctl restart nginx`

## SSL/TLS

If you want to add `SSL/TLS` to your configuration, you can use "Let's Encrypt." 

* First, you need to install `certbot`.
  ```bash
  apt-get update
  sudo apt-get install certbot
  apt-get install python3-certbot-nginx
  ```
* Now, we need to obtain the certificate for our domain name
  ```bash
  sudo certbot --nginx -d example.com -d www.example.com
  ```
