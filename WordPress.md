# WordPress

## Quick Start

### Requirements

### 1. everything else

[ref1](https://ubuntu.com/server/docs/install-and-configure-a-mysql-server) [ref2](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-20-04)
```sh
sudo apt install mysql-server && sudo systemctl restart mysql.service
sudo apt install php-fpm php-mysql
```
if sql db is elsewhere, change `bind_address` of the sql server within `/etc/mysql/mysql.conf.d/mysqld.cnf`

use the mysql client and create the database fit with user/pass, etc. ([ref](https://developer.wordpress.org/advanced-administration/before-install/creating-database/#using-the-mysql-client)):
```
$ sudo mysql
mysql> CREATE DATABASE wordpress;
mysql> CREATE USER "wordpressusername"@"localhost" IDENTIFIED BY "password";
mysql> GRANT ALL PRIVILEGES ON wordpress.* TO "wordpressusername"@"localhost";
mysql> FLUSH PRIVILEGES; 
mysql> EXIT
```

edit nginx.conf file ([ref](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-20-04)):
```conf
server {
        server_name wp.osieee.org www.wp.osieee.org;
        index index.html index.htm index.php;
        root /location/to/wordpress;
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

edit "listen = " on line 36 of `/etc/php/8.1/fpm/pool.d/www.conf` to ([ref](https://serverfault.com/questions/457911/nginx-php-fpm-502-bad-gateway)):
```
listen = 127.0.0.1:9000
```

then:
```sh
sudo systemctl restart php8.1-fpm.service 
sudo nginx -s reload
```

download wordpress ([ref](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)):
```sh
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo chown -R "$USER":www-data wordpress
```

(optional) install and configure phpmyadmin ([ref1](https://ubuntu.com/server/docs/how-to-install-and-configure-phpmyadmin) [ref2](https://developer.wordpress.org/advanced-administration/before-install/howto-install/) [ref3](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-an-ubuntu-20-04-server)):
```sh
sudo apt install phpmyadmin
sudo ln -s /usr/share/phpmyadmin /location/to/wordpress/phpmyadmin
```

go to https://wp.osieee.org and set up