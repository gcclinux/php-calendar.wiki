Welcome to the php-calendar wiki!
<br>
Simple installation guide on ubuntu to get you started.<br>
<br>
$ sudo apt install apache2<br>
$ sudo apt install php7.4 php7.4-curl php7.4-pgsql php7.4-mysql<br>
$ sudo systemctl restart apache2<br>
<br>
$ cd /var/www/html<br>
$ sudo wget https://github.com/gcclinux/php-calendar/blob/main/calendar_dev-2020-11-17.tar<br>
$ sudo tar xvf calendar_dev-2020-11-17.tar<br>
$ sudo chown -R www-data:www-data cal<br>
<br>
Go to http://localhost/cal/<br>