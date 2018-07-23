# alp - Access Log Profiler for LTSV
## LTSVとは？
Labeled Tab-Separated Valuesの略。   
テキストのフォーマット仕様で、ログ解析用に使用されることが多い。   
コロンで区切られたラベルと値の組み合わせ(key:value)をタブ区切りで表現したフォーマット。   
```
uri:/upload     status:400  size:13599  reqtime:0.280   apptime:0.150
uri:/downalod   status:200  size:12812  reqtime:0.330   apptime:0.210
uri:/item/new   status:200  size:29830  reqtime:0.050   apptime:0.050
uri:/item/fav   status:200  size:33123  reqtime:0.100   apptime:0.099
uri:/top        status:301  size:1256   reqtime:0.020   apptime:0.020
```

## alpを使うには？
1. nginx( /etc/nginx/nginx.conf )のログフォーマットをLTSVにする

```
log_format ltsv "time:$time_local"
    "\thost:$remote_addr"
    "\tforwardedfor:$http_x_forwarded_for"
    "\treq:$request"
    "\tmethod:$request_method"
    "\turi:$request_uri"
    "\tstatus:$status"
    "\tsize:$body_bytes_sent"
    "\treferer:$http_referer"
    "\tua:$http_user_agent"
    "\treqtime:$request_time"
    "\truntime:$upstream_http_x_runtime"
    "\tapptime:$upstream_response_time"
    "\tcache:$upstream_http_x_cache"
    "\tvhost:$host";
```

2. Githubからalpのソースをダウンロード
https://github.com/tkuchiki/alp/releases

3. コマンド実行
`cat access.log | ./alp --dump profile.dat`

4. コマンド実行結果 > アクセス毎の分析がしやすい！
```
+-------+-------+-------+-------+-------+-------+-------+-------+--------+-----------+-----------+-----------+-----------+--------+-------------------+
| COUNT |  MIN  |  MAX  |  SUM  |  AVG  |  P1   |  P50  |  P99  | STDDEV | MAX(BODY) | MIN(BODY) | SUM(BODY) | AVG(BODY) | METHOD |        URI        |
+-------+-------+-------+-------+-------+-------+-------+-------+--------+-----------+-----------+-----------+-----------+--------+-------------------+
| 2     | 0.123 | 0.123 | 0.246 | 0.123 | 0.123 | 0.123 | 0.123 |  0.000 |    56.000 |    56.000 |   112.000 |    56.000 | GET    | /foo/bar          |
| 1     | 0.135 | 0.135 | 0.135 | 0.135 | 0.135 | 0.135 | 0.135 |  0.000 |    15.000 |    15.000 |    15.000 |    15.000 | GET    | /diary/entry/1234 |
| 5     | 0.057 | 0.234 | 0.548 | 0.110 | 0.057 | 0.057 | 0.100 |  0.065 |    12.000 |    34.000 |   126.000 |    25.200 | POST   | /foo/bar          |
| 1     | 0.234 | 0.234 | 0.234 | 0.234 | 0.234 | 0.234 | 0.234 |  0.000 |    34.000 |    34.000 |    34.000 |    34.000 | POST   | /hoge/piyo        |
| 1     | 0.432 | 0.432 | 0.432 | 0.432 | 0.432 | 0.432 | 0.432 |  0.000 |    30.000 |    30.000 |    30.000 |    30.000 | GET    | /diary/entry/5678 |
+-------+-------+-------+-------+-------+-------+-------+-------+--------+-----------+-----------+-----------+-----------+--------+-------------------+
```