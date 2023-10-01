## SQLのスロークエリログ (MySQL)

スロークエリログを出力する設定

`/etc/MySQL/mysql.conf.d/mysqld.cnf` (Dockerの場合`webapp/etc/mysql/conf.d/my.cnf`) を書き換える

```cnf
[mysqld]
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mysql-slow.log
long_query_time = 0
```

スロークエリログの集計

```sh
mysqldumpslow /var/log/mysql/mysql-slow.log
```
