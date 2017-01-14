[nginx](http://nginx.org) is used as a web server. The app resides in `/opt/katastr.io` with its web-related parts being symlinked to the `/usr/share/nginx/katastr.io` directory. All the traffic is automatically redirected to the HTTPS.

Run `sudo systemctl enable nginx` to start nginx on boot.

To make server available on the net, the following command has to be run:
```
firewall-cmd --add-service https --permanent
```

[Let's Encrypt](https://letsencrypt.org) is used for SSL. It was installed and configured as mentioned [here](https://www.nginx.com/blog/free-certificates-lets-encrypt-and-nginx/) and is being periodically updated with cronjob.

## Sidenotes

If the web content should be delivered from any other directory, the following code has to be run beforehand.

```
sudo chcon -Rt httpd_sys_content_t /path/to/www
```