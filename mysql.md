##reset mysql root password
<http://dev.mysql.com/doc/refman/5.7/en/resetting-permissions.html>

mysql file must be owned by root user
`$ sudo chown root mysql-init.sql`
`-rw-r--r-- 1 root pi mysql-init.sql`

start mysqld_safe as root
`$ sudo mysqld_safe --user=mysql --init-file=/home/pi/mysql-init.sql --log-error=/home/pi/mysql-error.log`

##create database
`$ mysql -u root -p`

1. mysql> `CREATE DATABASE schaetzitdb;`
2. mysql> `GRANT ALL PRIVILEGES ON schaetzitdb.* TO 'schaetzituser' IDENTIFIED BY 'password of user';`
3. `$ mysql -u schaetzituser -p -h <ipaddress of mysql server>`