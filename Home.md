Welcome to the php-calendar wiki!
<br>
Simple installation guide on ubuntu to get you started.<br>
<br>
$ sudo apt install apache2<br>
$ sudo apt install php7.4 php7.4-curl php7.4-pgsql php7.4-mysql<br>
$ sudo systemctl apache2 mariadb<br>
$ sudo systemctl apache2 mariadb<br>
<br>
<I> NOTE you will also need to have a working database installed and configured, here is a example to help you start.</I><br>
<br>
<B> QUICK MariaDB on Ubuntu Example</B><br>
$ sudo apt update<br>
$ sudo apt install mariadb-server<br>
$ sudo mysql_secure_installation<br>
$ sudo mariadb<br>
MariaDB [(none)]> use mysql;<br>
MariaDB [mysql]> GRANT ALL ON *.* TO 'calendar'@'localhost' IDENTIFIED BY 'mypass' WITH GRANT OPTION;<br>
MariaDB [mysql]> FLUSH PRIVILEGES;<br>
MariaDB [mysql]> exit<br>
$ sudo systemctl restart mariadb<br>
$ sudo systemctl status mariadb<br>
<br>
<B> QUICK PostgreSQL 12 on Ubuntu Example</B><br>
$ sudo apt update<br>
$ sudo apt install postgresql-12 postgresql-client-12 postgresql-client-common postgresql-common<br>

<br>
<I>UPDATE - /etc/postgresql/12/main/pg_hba.conf</I><br>
Add this at the end!<br>
local   all             postgres                                peer<br>
host	all		all		0.0.0.0/0		md5<br>
<br>
<I>UPDATE - /etc/postgresql/12/main/postgresql.conf</I><br>
Add this at the end!<br>
listen_addresses = '*'<br>
<br>
$ sudo systemctl restart postgresql<br>
$ sudo systemctl status postgresql<br>
<br>
$ sudo -i -u postgres psql<br>
postgres=# ALTER USER postgres with password 'new_pass'; <br>
postgres=# CREATE DATABASE calendardb;<br>
postgres=# CREATE USER calendar WITH ENCRYPTED PASSWORD 'mypass';<br>
postgres=# GRANT ALL PRIVILEGES ON DATABASE calendardb TO calendar;<br>
<br>
<B> Now the fun part, the actual calendar </B><br>
<br>
$ cd /var/www/html<br>
$ sudo wget -qO php-calendar_latest.tar https://github.com/gcclinux/php-calendar/blob/main/php-calendar_latest.tar?raw=true<br>
$ sudo tar xvf php-calendar_latest.tar<br>
$ sudo chown -R www-data:www-data cal<br>
<br>
Go to http://localhost/cal/<br>
