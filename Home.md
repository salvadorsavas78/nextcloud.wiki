Welcome to the nextcloud wiki!

systemctl start apache2.service
systemctl status apache2.service

systemctl restart apache2

mysqld_safe --skip-grant-tables

mysql -u root

mysql_secure_installation

mysql -u root -p

create database nextcloud character set utf8 collate utf8_bin;
CREATE USER 'salvador'@'localhost' IDENTIFIED BY "XXX";
GRANT ALL PRIVILEGES ON * . * TO 'salvador'@'localhost';
GRANT ALL PRIVILEGES ON nextcloud.* to 'salvador'@'localhost';
FLUSH PRIVILEGES;
quit;

iptal CREATE DATABASE nextcloud;
iptal CREATE USER 'root'@'localhost' IDENTIFIED BY 'XXX*';
iptal GRANT ALL ON nextcloud.* TO 'salvador'@'localhost';
iptal FLUSH PRIVILEGES;

cd /tmp

wget https://download.nextcloud.com/server/releases/nextcloud-21.0.0.zip

apt-get install unzip

unzip nextcloud-*.zip

mkdir /var/www/html/nextcloud

cp -r nextcloud/ /var/www/html/nextcloud

chown -R www-data:www-data /var/www/html/nextcloud

mysql -u root
use mysql;
update user set plugin='' where User='root';
flush privileges;
\q;

maas=XXXXXXXX