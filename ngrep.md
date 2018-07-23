# ngrep
`ngrep -d eth0 -W byline -q port 80`
このコマンドで下記のようなパケットキャプチャを表示できる。
> T 113.39.78.98:60714 -> 172.17.0.2:80 [AP]  
> GET /favicon.ico HTTP/1.1.  
> Host: 18.179.25.247:8080.  
> Connection: keep-alive.  
> Pragma: no-cache.  
> Cache-Control: no-cache.  
> User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36.  
> Accept: image/webp,image/apng,image/*,*/*;q=0.8.  
> Referer: http://18.179.25.247:8080/.  
> Accept-Encoding: gzip, deflate.  
> Accept-Language: ja,en-US;q=0.9,en;q=0.8.  

## インストール方法
`yum install -y --enablerepo=epel ngrep`
``

