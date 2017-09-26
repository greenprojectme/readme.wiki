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
```
$ sudo mysql.server start

$ sudo nginx -s stop && sudo nginx
$ sudo nginx -s reload
$ sudo pkill nginx   
$ sudo nginx

$ sudo pkill php-fpm
$ sudo php-fpm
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
