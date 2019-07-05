redis 请求包解析

在 proto/nc_redis.c 中的 redis_parse_req 函数解析了 redis 请求包

redis 请求包有限状态机的符号图如下图所示：

![redis-req-simple](https://github.com/meetbill/twemproxy/blob/master/images/proto/redis-req-simple.png)

redis 请求包符号表转化图

![redis-req-all](https://github.com/meetbill/twemproxy/blob/master/images/proto/redis-req-all.png)

写成正式格式的 set skey value 一样的是`*3\r\n$3\r\nset\r\n$4\r\nskey\r\n$5\r\nvalue\r\n`。

对于这个 set 命令就是以 SW_REQ_TYPE（set），SW_KEY（skey ），SW_ARG1（value）组成的

redis 命令的基本的组成如下：SW_REQ_TYPE SW_KEY [SW_ARG1] [SW_ARG2] [SW_ARG3] ... [SW_ARGN]([] 里的可以出现或者不出现，视 SW_REQ_TYPE 的类型所示)，SW_KEY 可以是是多个。

如果是只有 SW_KEY 的是满足函数 redis_argx 的命令，带有 SW_ARG1 的是满足函数 redis_arg1 以及 redis_argkvx 的命令，带有 SW_ARG2 的是满足函数 redis_arg2 的命令，带有满足 SW_ARG3 的是函数 redis_arg3 的命令，带有 SW_ARGN 的是满足函数 redis_argn 以及 redis_argeval 的命令，为此我们可以画出代码 state 之间的转化关系
```
    enum {
         SW_START,
         SW_NARG,
         SW_NARG_LF,
         SW_REQ_TYPE_LEN,
         SW_REQ_TYPE_LEN_LF,
         SW_REQ_TYPE,
         SW_REQ_TYPE_LF,
         SW_KEY_LEN,
         SW_KEY_LEN_LF,
         SW_KEY,
         SW_KEY_LF,
         SW_ARG1_LEN,
         SW_ARG1_LEN_LF,
         SW_ARG1,
         SW_ARG1_LF,
         SW_ARG2_LEN,
         SW_ARG2_LEN_LF,
         SW_ARG2,
         SW_ARG2_LF,
         SW_ARG3_LEN,
         SW_ARG3_LEN_LF,
         SW_ARG3,
         SW_ARG3_LF,
         SW_ARGN_LEN,
         SW_ARGN_LEN_LF,
         SW_ARGN,
         SW_ARGN_LF,
         SW_SENTINEL
     } state;
```


redis 请求包状态转化图

通过这种方式 twemproxy 解析了 redis 的请求包，首先解析了每个包的类型，然后将每一个 key 的开始、结束指针记录到相应的包中，用来完成切片操作。这种有限状态机的方式不仅比正则表达式解析速度快，而且代码较为清晰。

redis 回复包解析

在 proto/nc_redis.c 中的 redis_parse_rsp 函数解析了 redis 请求包

这里用过符号区分了 redis 协议的回复包类型，这里的符号的意思就是指在上面《redis 协议》章节中提到的符号

SW_STATUS 是简单字符串

SW_ERROR 是错误

SW_INTEGER 是整数

SW_BULK 是大字符串

SW_MULTIBULK 是数组

下面是 redis 协议的解析状态：
```
    enum {
         SW_START,
         SW_STATUS,
         SW_ERROR,
         SW_INTEGER,
         SW_INTEGER_START,
         SW_SIMPLE,
         SW_BULK,
         SW_BULK_LF,
         SW_BULK_ARG,
         SW_BULK_ARG_LF,
         SW_MULTIBULK,
         SW_MULTIBULK_NARG_LF,
         SW_MULTIBULK_ARGN_LEN,
         SW_MULTIBULK_ARGN_LEN_LF,
         SW_MULTIBULK_ARGN,
         SW_MULTIBULK_ARGN_LF,
         SW_RUNTO_CRLF,
         SW_ALMOST_DONE,
         SW_SENTINEL
     } state;
```


redis 回复包状态转化图

![redis-response-all](https://github.com/meetbill/twemproxy/blob/master/images/proto/redis-response-all.png)

在这幅 redis 回复包状态转化图中，每个状态下面的条件，就是进入该状态的条件，通过这些，我们可以解析回复包。如：
```
*2\r\n
*3\r\n
:1\r\n
:2\r\n
:3\r\n
*2\r\n
+Foo\r\n
-Bar\r\n
```

