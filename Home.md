サーバ証明書、中間証明書、ルート証明書を結合する必要がある場合
=============
* Android の WebView からアクセスする場合とか、クライアントが中間証明書、ルート証明書などを持たない場合
* サーバ証明書、中間証明書、ルート証明書の順に、ファイルの内容を連結して、一つのファイルにするだけ。ただし、順番を間違えないように。
  new.cert

  ```
  ------
  ```

java の keystore に keytool で登録する
-----------------------------------

HTTPSサーバの証明書として使うには、`keytool -import .....` (TrustedCertEntryとして登録されてしまう)ではなく、下記でPrivateKeyEntryとして登録する。
'''
openssl pkcs12 -inkey private.key -in server.crt -export -out server.pkcs12
keytool -importkeystore -srckeystore server.pkcs12 -srcstoretype PKCS12 -destkeystore server.keystore
'''