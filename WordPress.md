# WordPress

## Quick Start

### Requirements

### 1. Dependencies

### 2. everything else
```sh
sudo apt install mysql-server && sudo systemctl restart mysql.service
sudo apt install php-fpm php-mysql
```

edit nginx.conf file
```conf
server {
        server_name wp.osieee.org www.wp.osieee.org;
        index index.html index.htm index.php;
        root /home/hub;
        location / {
                try_files $uri $uri/ =404;
        }
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass 127.0.0.1:9000;
        }
        location ~ /\.ht {
                deny all;
        }
}
```

edit "listen = " on line 36 of `/etc/php/8.1/fpm/pool.d/www.conf` to 
```
listen = 127.0.0.1:9000
```

then 

```sh
sudo systemctl restart php8.1-fpm.service 
sudo nginx -s reload
sudo apt install phpmyadmin
```