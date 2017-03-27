
Apache, NGINX and [Node Ecstatic](https://github.com/jfhbrook/node-ecstatic) servers are supported using **Server Mode**

## Enabling the directory indexing feature


### Apache Server 

**Option #1:** .htaccess Enabled
If you have .htaccess enabled, you're good to go!

**Option # 2:** Using Apache config file
Add directory option to Apache configuration file `/etc/httpd/httpd.conf` or `/etc/apache2/apache2.conf` most likely:

```
<Directory /var/www/mysite.com/>
  Options Indexes
</Directory>
```

Make sure to restart Apache.

```
/etc/init.d/httpd restart
OR
/etc/init.d/apache2 restart
```

---

### NGINX Server

Verify that your `nginx.conf` has the `autoindex on` option:

```
server {
        listen 80;
        root "path to the directory of files";
        index index.html index.htm;
        server_name "name of the virtual host";

        location / {
                try_files $uri $uri/ /index.html;
                autoindex on;
                autoindex_exact_size off;
        }
}
```