# TLS証明書の更新
ISUNARABEのイメージ内の証明書は期限切れになっているので以下のコマンドを実行して証明書の更新とnginxの再起動を行う。
## ISUCON12q
```
#!/bin/bash

curl -L -s -o /etc/nginx/tls/fullchain.pem https://github.com/KOBA789/t.isucon.pw/releases/latest/download/fullchain.pem
curl -L -s -o /etc/nginx/tls/key.pem https://github.com/KOBA789/t.isucon.pw/releases/latest/download/key.pem

sudo chmod 0600 /etc/nginx/tls/fullchain.pem
sudo chmod 0600 /etc/nginx/tls/key.pem

sudo systemctl reload nginx
```

## ISUCON13
```
#!/bin/bash

curl -L -s -o /etc/nginx/tls/_.t.isucon.pw.crt https://github.com/KOBA789/t.isucon.pw/releases/latest/download/fullchain.pem
curl -L -s -o /etc/nginx/tls/_.t.isucon.pw.key https://github.com/KOBA789/t.isucon.pw/releases/latest/download/key.pem

sudo chmod 0600 /etc/nginx/tls/_.t.isucon.pw.crt
sudo chmod 0600 /etc/nginx/tls/_.t.isucon.pw.key

sudo systemctl reload nginx
```