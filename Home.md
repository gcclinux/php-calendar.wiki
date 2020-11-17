Welcome to the php-calendar wiki!

Simple installation guide on ubuntu to get you started.

$ sudo apt install apache2
$ sudo apt install php7.4 php7.4-curl php7.4-pgsql php7.4-mysql
$ sudo systemctl restart apache2

$ cd /var/www/html
$ sudo wget https://github.com/gcclinux/php-calendar/blob/main/calendar_dev-2020-11-17.tar
$ sudo tar xvf calendar_dev-2020-11-17.tar
$ sudo chown -R www-data:www-data cal

Go to http://localhost/cal/