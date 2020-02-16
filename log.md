## 日志

<!-- vim-markdown-toc GFM -->

* [常用日志](#常用日志)
    * [请求 ip](#请求-ip)
* [case](#case)
    * [连接数打满后 fd 开始逐渐减少，CPU 直接从 100% 降到 5% 以下](#连接数打满后-fd-开始逐渐减少cpu-直接从-100-降到-5-以下)

<!-- vim-markdown-toc -->
## 常用日志

### 请求 ip
```
[2019-09-10 19:01:27.869] nc_proxy.c:xxx accepted c 2609 on p 36 from '127.0.0.1:30605'
```
> 具体访问请求
```
[NOTICE][2019-10-31 21:19:58.393] nc_request.c:96 req 42070 done on c 174 req_time 0.091 msec type REQ_REDIS_GET narg 2 req_len 59 rsp_len 467 key0 'xxxx' peer 'xx.xx.xx.xx:47236' done 1 error 0
```

## case

### 连接数打满后 fd 开始逐渐减少，CPU 直接从 100% 降到 5% 以下

> fd 打满
```
[CRIT][2020-02-13 09:45:24.501] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
[CRIT][2020-02-13 09:45:24.501] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
[CRIT][2020-02-13 09:45:24.502] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
[CRIT][2020-02-13 09:45:24.502] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
[CRIT][2020-02-13 09:45:24.502] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
[CRIT][2020-02-13 09:45:24.503] nc_proxy.c:316 accept on p 172 with max fds 10240 used connections 9480 max client connections 10047 curr client connections 9110 failed: Too many open files
```
> 其他日志
```
[ERROR][2020-02-16 05:59:51.030] nc_response.c:122 s 772 active 0 is done
[ERROR][2020-02-16 05:59:52.289] nc_response.c:122 s 261 active 0 is done
[ERROR][2020-02-16 05:59:56.312] nc_response.c:122 s 1215 active 0 is done
[ERROR][2020-02-16 05:59:57.391] nc_response.c:122 s 794 active 0 is done
[ERROR][2020-02-16 06:00:01.234] nc_response.c:122 s 1116 active 0 is done
[ERROR][2020-02-16 06:00:02.387] nc_response.c:122 s 703 active 0 is done
```
