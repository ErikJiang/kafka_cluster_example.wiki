# 使用 Apache Bench 进行测试

文档见：[Apache HTTP server benchmarking tool](http://httpd.apache.org/docs/2.4/programs/ab.html)

---

``` sh
$ ab
Usage: ab [options] [http[s]://]hostname[:port]/path
Options are:
    -n requests     Number of requests to perform # 执行请求总数
    -c concurrency  Number of multiple requests to make at a time # 单次并发请求数
    -t timelimit    Seconds to max. to spend on benchmarking # 测试所需时间上限（单位：秒）
                    This implies -n 50000
    -s timeout      Seconds to max. wait for each response # 等待每个响应的时间（单位：秒）
                    Default is 30 seconds
    -b windowsize   Size of TCP send/receive buffer, in bytes # TCP 发送/接收 缓存 buffer 大小设置（单位：字节）
    -B address      Address to bind to when making outgoing connections # 指定发起连接时所绑定的地址
    -p postfile     File containing data to POST. Remember also to set -T # POST 请求数据文件指定
    -u putfile      File containing data to PUT. Remember also to set -T # PUT 请求数据文件指定
    -T content-type Content-type header to use for POST/PUT data, eg. # 当进行 POST/PUT 请求时，设置 Content-type 头信息
                    'application/x-www-form-urlencoded'
                    Default is 'text/plain'
    -v verbosity    How much troubleshooting info to print # 故障排除信息打印数量设置
    -w              Print out results in HTML tables # 以 HTML 表格形式打印输出结果
    -i              Use HEAD instead of GET # 使用 HEAD 代替 GET
    -x attributes   String to insert as table attributes 
    -y attributes   String to insert as tr attributes
    -z attributes   String to insert as td or th attributes
    -C attribute    Add cookie, eg. 'Apache=1234'. (repeatable)
    -H attribute    Add Arbitrary header line, eg. 'Accept-Encoding: gzip'
                    Inserted after all normal header lines. (repeatable)
    -A attribute    Add Basic WWW Authentication, the attributes
                    are a colon separated username and password.
    -P attribute    Add Basic Proxy Authentication, the attributes
                    are a colon separated username and password.
    -X proxy:port   Proxyserver and port number to use
    -V              Print version number and exit
    -k              Use HTTP KeepAlive feature
    -d              Do not show percentiles served table.
    -S              Do not show confidence estimators and warnings.
    -q              Do not show progress when doing more than 150 requests
    -g filename     Output collected data to gnuplot format file.
    -e filename     Output CSV file with percentages served
    -r              Don't exit on socket receive errors.
    -h              Display usage information (this message)
    -Z ciphersuite  Specify SSL/TLS cipher suite (See openssl ciphers)
    -f protocol     Specify SSL/TLS protocol
                    (SSL2, SSL3, TLS1, TLS1.1, TLS1.2 or ALL)

```

本实例测试命令如下：

``` sh
$ ab -n100 -c10 -T application/json -p test/ab_post_test.json http://127.0.0.1:9000/api/v1/data
```
这条命令指定如下信息：
1. 总请求数为 100；
2. 单次并发数为 10；
3. 头信息 Content-Type 设置为：`application/json`；
4. 指定 POST 请求，且请求参数从 `test/ab_post_test.json` 文件中读取；
5. 向地址：http://127.0.0.1:9000/api/v1/data 发送该请求；

---
