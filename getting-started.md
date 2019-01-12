## What is this?

This is a series of steps to take to get Maxwell up and running.  
They are:

1. Download Maxwell.
1. Turn on row-based replication for your mysql.
1. Grant maxwell permissions to replicate from mysql.
1. Choose a producer & start up Maxwell

## Give me an example.

1.

```
curl -sLo - https://github.com/zendesk/maxwell/releases/download/v1.19.4/maxwell-1.19.4.tar.gz | tar zxvf -
```

2.

```
$ vi my.cnf

[mysqld]
binlog_format=row
```

3. 

```
mysql> GRANT ALL on maxwell.* to 'maxwell'@'%' identified by 'XXXXXX';
mysql> GRANT SELECT, REPLICATION CLIENT, REPLICATION SLAVE on *.* to 'maxwell'@'%';
mysql> GRANT SELECT, REPLICATION CLIENT, REPLICATION SLAVE on *.* to 'maxwell'@'localhost' identified by 'XXXXXX';
mysql> GRANT ALL on maxwell.* to 'maxwell'@'localhost';
```

4. 

```
bin/maxwell --user='maxwell' --password='XXXXXX' --host='127.0.0.1' --producer=stdout
```

## What else relates?
[Downloading Maxwell](download), [Row-based replication](mysql#row-based), [Permissions](mysql#permissions), [Producers](producers) 