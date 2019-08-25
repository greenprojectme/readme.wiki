### Xcode
[Xcode (app store)](https://itunes.apple.com/de/app/xcode/id497799835)

```bash
$ sudo xcode-select --install
```

В Xcode, нажмите `⌘ + ,` для доступа к настройкам и перейдите на вкладку Locations.
Установите _Command Line Tools_ на последнюю доступную версию

### homebrew
```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew doctor
> Your system is ready to brew.
$ brew update && brew upgrade
```

### PHP
```bash
$ brew tap homebrew/dupes
$ brew tap homebrew/php

$ brew install --without-apache --with-fpm --with-mysql php71
```

#### PHP-cli
2 строка необходима, если вы используете _zsh_
```bash
$ echo 'export PATH="/usr/local/sbin:$PATH"' >> ~/.bash_profile && . ~/.bash_profile
$ echo 'export PATH="/usr/local/sbin:$PATH"' >> ~/.zshrc && . ~/.zshrc
```

### MySQL
```bash
$ brew install mysql
$ mysql.server start
```

#### MySQL secure
```bash
$ sudo mysql_secure_installation
```
установите пароль для пользователя _root_, запретите авторизацию с удаленных IP и удалите анонимных пользователей и тестовые таблицы.

#### MySQL test
```bash
$ mysql -uroot -p
> show databases;
> exit;
```

#### NGINX
```bash
$ brew install nginx
```

#### PHP-PDO
> Измените `"host"` в `connect.php` с `"localhost"` на `"127.0.0.1"`
```php
$db = new PDO("mysql:host=localhost;dbname=database;port=3306", "root", "PASSWORD"); // плохо
$db = new PDO("mysql:host=127.0.0.1;dbname=database;port=3306", "root", "PASSWORD"); // хорошо
```

---
### restart
```bash
$ sudo mysql.server start

$ sudo pkill php-fpm
$ sudo php-fpm

$ sudo nginx -s stop && sudo nginx
$ sudo nginx -s reload
$ sudo pkill nginx   
$ sudo nginx

$ sudo /etc/init.d/php-fastcgi start ;???
```

### configs
- /usr/local/etc/php/7.1/php.ini
- /usr/local/etc/nginx/nginx.conf
- /usr/local/etc/php/7.1/php-fpm.d/www.conf
- /usr/local/etc/php/7.1/php-fpm.conf

### problems
> Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)
```bash
$ sudo mysql.server start
```

> The server quit without updating PID file (/usr/local/var/mysql/*.local.pid).
```shell
$ ls /usr/local/var/mysql/
$ mv /usr/local/var/mysql/old-name.local.pid /usr/local/var/mysql/*.local.pid
$ sudo mysql.server start
```

> failed to open / load configuration file '/private/etc/php-fpm.conf'
```bash
$ sudo cp /private/etc/php-fpm.conf.default /private/etc/php-fpm.conf
```

> failed to open error_log (/usr/var/log/php-fpm.log): ...
```bash
$ sudo 
```

> unable to bind listening socket for address '127.0.0.1:9000': Address already in use
```bash
$ sudo pkill php-fpm && sudo php-fpm
```
Вообще, лучше настроить обмен данными через `unix:/usr/local/var/run/php-fpm.sock`

> connect() to `unix:/usr/local/var/run/php-fpm.sock` failed (No such file or directory) while connecting to upstream
```bash
$ cd /usr/local/var/run
$ sudo chmod 666 php-fpm.sock
```
Также, в файле `/usr/local/etc/php/7.1/php-fpm.conf` или `/usr/local/etc/php/7.1/php-fpm.d/www.conf` надо изменить параметры:
```ini
listen.owner = %user_name%
listen.group = staff
listen.mode  = 0666
```

> 502 Bad Gateway
```

```

> File not found.

Убедитесь, что в `/usr/local/etc/php/7.1/php-fpm.d/www.conf` значение
```ini
listen = /var/run/php-fpm.sock
; или
listen = 127.0.0.1:9000
```
совпадает с значением _fastcgi_pass_ в файле `/usr/local/etc/nginx/nginx.conf`
```nginx
server {
    ...
    location ~ \.php$ {
        fastcgi_pass unix:/usr/local/var/run/php-fpm.sock;
        # или, соответственно
        fastcgi_pass 127.0.0.1:9000;
        ...
    }
}
```
если потребовались изменения, перезапустите серверы _php-fpm_ и _nginx_
```bash
$ sudo pkill php-fpm && sudo php-fpm && sudo nginx -s stop && sudo nginx
```