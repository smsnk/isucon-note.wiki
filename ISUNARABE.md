# TLS証明書の更新
ISUNARABEのイメージ内の証明書は期限切れになっているので以下のコマンドを実行して証明書の更新とnginxの再起動を行う。
## ISUCON12q
```
bash <(curl -s https://raw.githubusercontent.com/smsnk/isucon-note/main/isunarabe/update_cert_12q.sh)
```

## ISUCON13
```
bash <(curl -s https://raw.githubusercontent.com/smsnk/isucon-note/main/isunarabe/update_cert_13.sh)
```