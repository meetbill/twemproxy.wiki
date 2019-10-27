## Twemproxy 学习笔记

> * [源码分析](https://github.com/meetbill/twemproxy/wiki/code)
> * [twemproxy 启动流程](https://github.com/meetbill/twemproxy/wiki/server_start)
> * [整体模块图](https://github.com/meetbill/twemproxy/wiki/twemproxy_struct)
> * [核心数据结构](https://github.com/meetbill/twemproxy/wiki/twemproxy_struct_core)
> * 协议
>   * [redis 请求包解析](https://github.com/meetbill/twemproxy/wiki/twemproxy_redis)
> * [日志](https://github.com/meetbill/twemproxy/wiki/log)

## Twemproxy 分片策略
如果代理的是当做存储使用的话，则需要做好分片，可以有如下几种方法实现
> proxy 侧 range
```
  distribution: range
  servers:
  - 127.0.0.1:3900 r- bj 0-65536
  - 127.0.0.1:4100 rw bj 0-65536
```
> proxy 侧 slot，由元数据服务器更新 proxy 的拓扑
```
  hash: crc16
  distribution: slot
  servers:
   - server1
     127.0.0.1:2000:1
     127.0.0.1:2000:1
     127.0.0.1:2100:1
   - server2
     127.0.0.1:2200:1
     127.0.0.1:2200:1
     127.0.0.1:2300:1
```
> redis cluster，proxy 内部 move
```
  hash: crc16
  distribution: random
  servers:
  - 127.0.0.1:2900:1
  - 127.0.0.1:2800:1
  - 127.0.0.1:2200:1
```