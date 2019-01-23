
<!-- vim-markdown-toc GFM -->

* [Twemproxy 启动流程](#twemproxy-启动流程)

<!-- vim-markdown-toc -->
## Twemproxy 启动流程
Twemproxy 是以 c 语言编写的，其整体入口在 main 函数中。

main 启动流程
![arch](https://github.com/meetbill/twemproxy/blob/master/images/arch/twemproxy_main.png)

grep “main”，我们可以看到在文件 nc.c 中的 main 函数。开篇我们可以看到定义了一个变量，
```
struct instance nci;
```
下边我们看下这个 instance 的定义：
```
struct instance {
    struct context  *ctx;                        /* active context */
    int             log_level;                   /* log level */
    char            *log_filename;               /* log filename */
    char            *conf_filename;              /* configuration filename */
    uint16_t        stats_port;                  /* stats monitoring port */
    int             stats_interval;              /* stats aggregation interval */
    char            *stats_addr;                 /* stats monitoring addr */
    char            hostname[NC_MAXHOSTNAMELEN]; /* hostname */
    size_t          mbuf_chunk_size;             /* mbuf chunk size */  // 可以指定 buf 的大小
    pid_t           pid;                         /* process id */
    char            *pid_filename;               /* pid filename */
    unsigned        pidfile:1;                   /* pid file created? */
    char            *lua_path;                   /* lua script path */   // 这个在 context 中也有记录了，在这是否有重复？
};

```
> * 这个 instance 就相当于是一个 twemproxy 实例
>   * 一个 twemproxy 进程对应一个 instance，后边整个程序的初始化很多都会用到。
>   * 注意：这里面 一个 instance 对应于一个 context
>   * 一个 context 维护一个 server pool 列表。也就是说一个 instance 可以包含多个 server pool.
> * 调用 nc_set_default_options（） 用来设置 instance 实例 nci 的各项参数的默认值。
> * 调用 nc_get_options（），读取命令行参数，如果有则覆盖上一个函数所设置的默认参数。
> * 如配置 -t 选项 nc_test_conf : 用于对配置文件做检查，以确保配置文件格式的正确。
> * 之后调用 nc_pre_run，启动之前做一些预处理，包括：
>   * 初始化日志级别以及日志文件；
>   * 设置是否后台运行；
>   * 对信号做初始化处理；
>   * 是否创建 pid 文件。
> * 接下来调用 nc_run 开始启动 proxy；
>   * 这个函数完成的工作就是调用 core_start 创建 context,
>   * 然后进入死循环调用 core_loop 开始整个事件循环的处理，接受请求并处理
>     * 当然，core_start 以及 core_loop 这两个函数里边还包含了大量的处理工作，包括，配置文件解析以及读取，相关组件 (server_pool，conf,context) 的初始化等等，这些后边详细讲述。

启动后，整体结构可以用下面的图进行一个描述：

![arch](https://github.com/meetbill/twemproxy/blob/master/images/arch/twemproxy-server_pool.png)
