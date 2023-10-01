## エンドポイントの統計 (nginx)

### nginxのログフォーマットを統計が取れるようJSONにする設定

`/etc/nginx/nginx.conf` (Dockerの場合 `webapp/etc/nginx.conf`) のhttpディレクティブの中のlog_formatを以下に変更する

```
log_format json escape=json '{"time":"$time_iso8601",'
  '"host":"$remote_addr",'
  '"port":$remote_port,'
  '"method":"$request_method",'
  '"uri":"$request_uri",'
  '"status":"$status",'
  '"body_bytes":$body_bytes_sent,'
  '"referer":"$http_referer",'
  '"ua":"$http_user_agent",'
  '"request_time":"$request_time",'
  '"response_time":"$upstream_response_time"}';

access_log /var/log/nginx/access.log json;
```

`systemctl reload nginx` で設定を反映する

### alpによる集計

alpのリリース: https://github.com/tkuchiki/alp/releases

使用例

```
alp json -r --file nginx.log -m "/api/organizer/competition/\w+/finish,/api/player/competition/\w+/ranking"
```

|オプション|説明|
|-|-|
|-r|降順の指定|
|-m|エンドポイントの同一視を正規表現で指定。カンマ区切りで複数指定可能|

alpがどのキーを見るかのマニュアル: https://github.com/tkuchiki/alp/blob/main/README.ja.md#ltsv

## SQLのスロークエリログ (MySQL)

### スロークエリログを出力する設定

`/etc/MySQL/mysql.conf.d/mysqld.cnf` (Dockerの場合`webapp/etc/mysql/conf.d/my.cnf`) を書き換える

```cnf
[mysqld]
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mysql-slow.log
long_query_time = 0
```

`systemctl reload mysql` で設定を反映する

### スロークエリログの集計

```sh
mysqldumpslow /var/log/mysql/mysql-slow.log
```
