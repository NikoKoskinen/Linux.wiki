# OSticket järjestelmän luonti linuxissa

osticket.com/ -> downloads
mysql
-- muunna tiedot
CREATE DATABASE ost_db;
GRANT ALL PRIVILEGES ON ost_db.* TO ost_user@localhost IDENTIFIED BY "Q2werty";
FLUSH PRIVILEGES;
QUIT;

dnf -y install epel-release
dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
dnf -y install yum-utils

dnf module reset php -y
dnf module install php:remi-8.0 -y

dnf -y install php php-{fpm,mysqlnd,pear,cgi,common,curl,gettext,zip,opcache,apcu,imap,intl,gd,bcmath} -y

yum -y install curl wget unzip vim
ls /home/user/Downloads <- ladattu tiedoston lokaatio (Huom kohta 2)
cd /var/www
mkdir osTicket
cd /var/osTicket
unzip /home/user/Downloads/osTicket-v1.17
ls -l ( 2kansiota)

cd /var/www
cd osTicket
cd upload/include
cp ost-sampleconfig.php ost-config.php

cd
nano /etc/httpd/conf.d/osT.conf
Timeout 600
ProxyTimeout 600

Alias /ost "/var/www/osTicket/upload"
<Directory "/var/www/osTicket">
    Options FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
systemctl restart httpd
chown -R apache:apache /var/www/osTicket

http://127.0.0.1/ost/
Syötä tiedot 
syötä_conffi tiedot (kohta 6)

cd /var/www/osTicket/upload/
chmod 0644 include/ost-config.php

- haetaan tiedot käyttäjätiedoista -
mysql
use ost_db
select * from ost_staff;