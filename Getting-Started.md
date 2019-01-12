## What is this?

This is a series of steps to take to get Maxwell up and running:  

1. Download Maxwell.
1. Turn on row-based replication for your mysql.
1. Grant maxwell permissions to replicate from mysql.
1. Choose a producer & start up Maxwell

## Give me an example.


```
$ curl -sLo - https://github.com/zendesk/maxwell/releases/download/v1.19.4/maxwell-1.19.4.tar.gz | tar zxvf -
$ vi my.cnf

[mysqld]
binlog_format=row

$ mysql
mysql> GRANT ALL on maxwell.* to 'maxwell'@'%' identified by 'XXXXXX';
mysql> GRANT SELECT, REPLICATION CLIENT, REPLICATION SLAVE on *.* to 'maxwell'@'%';
mysql> GRANT SELECT, REPLICATION CLIENT, REPLICATION SLAVE on *.* to 'maxwell'@'localhost' identified by 'XXXXXX';
mysql> GRANT ALL on maxwell.* to 'maxwell'@'localhost';

$ bin/maxwell --user='maxwell' --password='XXXXXX' --host='127.0.0.1' --producer=stdout
```

## What else relates?
[Downloading Maxwell](download), [Row-based replication](Mysql-Configuration#row-based), [Permissions](mysql#permissions), [Producers](producers) 