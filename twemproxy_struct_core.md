## 核心数据结构

proxy 的代码逻辑非常清晰，整体模块中核心的数据结构以及关联关系如上面的图所示，整个 proxy 的核心数据结构主要是以下的几个部分：

<!-- vim-markdown-toc GFM -->

* [instance proxy 实例](#instance-proxy-实例)
* [context 全局配置，状态，后端机器列表等配置](#context-全局配置状态后端机器列表等配置)
* [server_pool 后端机器池](#server_pool-后端机器池)
* [server 后端 Redis 或者 Memcache 实例](#server-后端-redis-或者-memcache-实例)
* [conn 网络连接相关结构](#conn-网络连接相关结构)
* [msg 请求体或响应](#msg-请求体或响应)
* [mbuf 中用来保存请求或者响应内容的链表](#mbuf-中用来保存请求或者响应内容的链表)

<!-- vim-markdown-toc -->

下面，分别对这几个核心的数据结构进行逐一的讲解：

## instance proxy 实例

instance 代表一个 proxy 实例，在整个服务中是唯一的，属于一个单例，它的作用主要是用来保存和 proxy 服务相关的一些属性，包括服务端口，日志路径，pid 记录等属性，数据结构代码定义如下：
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
## context 全局配置，状态，后端机器列表等配置

context，意为上下文，即可认为这个是保存服务的一些全局配置或者一些全局的对象，可以暂且认为是服务的全局大容器，这里面保存了服务相关的配置文件，服务状态，server_pool 列表（一个 context 里面可以放多个 server_pool，所以这里用一个数组来进行存储），连接数，超时设置等，数据结构定义代码如下：
```
struct context {
    uint32_t           id;          /* unique context id */
    struct conf        *cf;         /* configuration */  // 配置文件
    struct stats       *stats;      /* stats */          // 状态
    struct array       pool;        /* server_pool[] */   // 后端机器列表，这个列表的更新机制是什么样的？？？
    struct event_base  *evb;        /* event base */      // 事件处理
    int                max_timeout; /* max timeout in msec */  // 超时时间的设置
    int                timeout;     /* timeout in msec */
    int64_t            next_tick;   /* next tick */
    uint32_t           max_nfd;     /* max # files */
    uint32_t           max_ncconn;  /* max # client connections */   // 连接数的大小
    uint32_t           max_nsconn;  /* max # server connections */
    char               *lua_path;   /* lua script path copy from instance*/  //lua 脚本的位置
};
```

## server_pool 后端机器池

server_pool 是一个比较复杂的一个结构，里面保存和很多跟后端连接以及和客户端连接很相关的一些属性，详细的结构的定义如下：
```
struct server_pool {
    //context 自身属性
    uint32_t           idx;                  /* pool index */
    struct context     *ctx;                 /* owner context */
    struct string      name;                 /* pool name (ref in conf_pool) */
    struct string      addrstr;              /* pool address (ref in conf_pool) */
    struct string      redis_auth;           /* redis_auth password */
    uint16_t           port;                 /* port */
    int                family;               /* socket family */
    socklen_t          addrlen;              /* socket length */
    struct sockaddr    *addr;                /* socket address (ref in conf_pool) */
    mode_t             perm;                 /* socket permission */
    int                dist_type;            /* distribution type (dist_type_t) */
    int                key_hash_type;        /* key hash type (hash_type_t) */
    hash_t             key_hash;             /* key hasher */
    struct string      hash_tag;             /* key hash tag (ref in conf_pool) */
    int                timeout;              /* timeout in msec */
    // 连接队列
    struct conn        *p_conn;              /* proxy connection (listener) */
    uint32_t           nc_conn_q;            /* # client connection */
    struct conn_tqh    c_conn_q;             /* client connection q */
    // 后端 server 的属性
    struct array       server;               /* server[] */
    uint32_t           ncontinuum;           /* # continuum points */
    uint32_t           nserver_continuum;    /* # servers - live and dead on continuum (const) */
    struct continuum   *continuum;           /* continuum */
    uint32_t           nlive_server;         /* # live server */
    int64_t            next_rebuild;         /* next distribution rebuild time in usec */
    // 队列长度？
    int                backlog;              /* listen backlog */
    int                redis_db;             /* redis database to connect to */  // 连接哪个数据库
    uint32_t           client_connections;   /* maximum # client connection */
    uint32_t           server_max_nodes;     /* maximun backend nodes */       // 后端的最大节点数
    uint32_t           server_connections;   /* maximum # server connection */   // 后端机器列表的最大连接数
    int64_t            server_retry_timeout; /* server retry timeout in usec */
    uint32_t           server_failure_limit; /* server failure limit */
    uint32_t           msg_max_length_limit; /* msg max length limit */    //msg 长度限制
    unsigned           auto_eject_hosts:1;   /* auto_eject_hosts? */       // 自动踢出坏的实例
    unsigned           preconnect:1;         /* preconnect? */          // 预先连接？
    unsigned           slowlog;              /* slowlog? */
    int64_t            slowlog_slower_than;  /* slowlog time setting */   //slowlog 的判定标准定义
    unsigned           redis:1;              /* redis? */
    unsigned           rediscluster:1;       /* rediscluster? */
    unsigned           need_update_slots:1;  /* need_update_slots(rediscluster) */   // 是否需要更新 slot
    pool_tick_t        pool_tick;            /* ticker */
    int64_t            ticks_left;
    struct string      zone;                 /* avaliablity zone */                 //pool 所在的地域
    struct string      env;                  /* env type: online or offline. [default:online] */
    struct hash_table  *server_table;        /* address(ip:port) to server map */

    struct replicaset  *slots[REDIS_CLUSTER_SLOTS];             // 所有的主，每个 slot 属于一个 master 掌管
    pthread_t          script_thread;
    int                notify_fd[2];         /* pipe fd to notify thread */
    char               probebuf[REDIS_PROBE_BUF_SIZE];
    int                nprobebuf;
    volatile int       probebuf_busy;
    lua_State *L;
    //lua 脚本处理后端 server 更新相关的逻辑
    // 开了单独的线程进行这部分逻辑的处理
    /* added for lua script thread */
    unsigned           first_update:1;
    unsigned           ffi_server_update:1;
    unsigned           ffi_slots_update:1;
    struct array       ffi_server;
    struct replicaset  *ffi_slots[REDIS_CLUSTER_SLOTS];
    int                pool_tick_count;
    unsigned           tcpkeepalive:1;       /* tcpkeepalive? */
    int                tcpkeepidle;
    int                tcpkeepintval;
    int                tcpkeepcnt;
};
```
## server 后端 Redis 或者 Memcache 实例
server 表示的是后端的 Redis 或者 Memcache 实例，维护了一个连接队列和一些后端 server 的属性，并不是特别的复杂，数据结构的代码定义如下所示：
```
struct server {
    uint32_t           idx;           /* server index */
    struct server_pool *owner;        /* owner pool */   // 属于哪个 pool
    struct string      pname;         /* name:port:weight (ref in conf_server) */
    struct string      name;          /* name (ref in conf_server) */
    uint16_t           port;          /* port */
    uint32_t           weight;        /* weight */   // 这个 weight 有什么作用呢？
    int                family;        /* socket family */
    socklen_t          addrlen;       /* socket length */
    struct sockinfo    sockinfo;      //socket 信息描述
    struct sockaddr    *addr;         /* socket address (ref in conf_server) */
    uint32_t           ns_conn_q;     /* # server connection */
    struct conn_tqh    s_conn_q;      /* server connection q */  // 连接队列
    int64_t            next_retry;    /* next retry time in usec */
    uint32_t           failure_count; /* # consecutive failures */   // 失败次数
    bool               auto_ban_flag; /* if disconnect, set true */
    int64_t            lift_ban_time; /* if set auto_ban_flag , lift banne time */
    unsigned           local_idc:1;   /* flag if backend server in local idc */  // 后端机器是否是本机房的？
};

```

## conn 网络连接相关结构
conn 是整个 proxy 中一个比较核心的数据结构，它需要维护网络连接相关的属性，数据读写相关的回调函数，以及几个比较重要的消息队列，用来处理数据读写相关的事情，数据结构的代码定义如下：
```
struct conn {
    TAILQ_ENTRY(conn)   conn_tqe;      /* link in server_pool / server / free q */
    void                *owner;        /* connection owner - server_pool / server */  // 连接的归属，可以是 client，也可以是后端的 server
    //socket 相关的一些属性
    int                 sd;            /* socket descriptor */
    int                 family;        /* socket address family */
    socklen_t           addrlen;       /* socket length */
    struct sockaddr     *addr;         /* socket address (ref in server or server_pool) */
    // 消息相关的结构
    struct msg_tqh      imsg_q;        /* incoming request Q */
    struct msg_tqh      omsg_q;        /* outstanding request Q */
    struct msg          *rmsg;         /* current message being rcvd */   // 当前正在被接收的消息
    struct msg          *smsg;         /* current message being sent */
    // 一些相关的处理函数
    conn_recv_t         recv;          /* recv (read) handler */
    conn_recv_next_t    recv_next;     /* recv next message handler */
    conn_recv_done_t    recv_done;     /* read done handler */
    conn_send_t         send;          /* send (write) handler */
    conn_send_next_t    send_next;     /* write next message handler */
    conn_send_done_t    send_done;     /* write done handler */
    conn_close_t        close;         /* close handler */
    conn_active_t       active;        /* active? handler */
    conn_post_connect_t post_connect;  /* post connect handler */
    conn_swallow_msg_t  swallow_msg;   /* react on messages to be swallowed */
    // 入队操作
    conn_ref_t          ref;           /* connection reference handler */
    conn_unref_t        unref;         /* connection unreference handler */
    // 消息队列相关的操作函数
    conn_msgq_t         enqueue_inq;   /* connection inq msg enqueue handler */   // 入队函数
    conn_msgq_t         dequeue_inq;   /* connection inq msg dequeue handler */   // 出队函数
    conn_msgq_t         enqueue_outq;  /* connection outq msg enqueue handler */  // 入队函数
    conn_msgq_t         dequeue_outq;  /* connection outq msg dequeue handler */   // 出队函数
    // 读写量的统计
    size_t              recv_bytes;    /* received (read) bytes */
    size_t              send_bytes;    /* sent (written) bytes */
    uint32_t            events;        /* connection io events */
    err_t               err;           /* connection errno */
    unsigned            recv_active:1; /* recv active? */
    unsigned            recv_ready:1;  /* recv ready? */
    unsigned            send_active:1; /* send active? */
    unsigned            send_ready:1;  /* send ready? */
    unsigned            client:1;      /* client? or server? */
    unsigned            proxy:1;       /* proxy? */
    unsigned            connecting:1;  /* connecting? */
    unsigned            connected:1;   /* connected? */
    unsigned            eof:1;         /* eof? aka passive close? */  // 被动关闭？
    unsigned            done:1;        /* done? aka close? */
    unsigned            redis:1;       /* redis? */
    unsigned            need_auth:1;   /* need_auth? */
};

```

## msg 请求体或响应

msg 代表一个请求体，或者一个 response, 对于 mget 之类，它还会代表原 request 解析后的一个子 request:
```
struct msg {
    TAILQ_ENTRY(msg)     c_tqe;           /* link in client q */
    TAILQ_ENTRY(msg)     s_tqe;           /* link in server q */
    TAILQ_ENTRY(msg)     m_tqe;           /* link in send q / free q */
    uint64_t             id;              /* message id */
    struct msg           *peer;           /* message peer */
    struct conn          *owner;          /* message owner - client | server */
    struct rbnode        tmo_rbe;         /* entry in rbtree */   // 红黑树的节点
    struct mhdr          mhdr;            /* message mbuf header */
    uint32_t             mlen;            /* message length */
    int64_t              start_ts;        /* request start timestamp in usec */
    int                  state;           /* current parser state */
    uint8_t              *pos;            /* parser position marker */   // 消息读取相关
    uint8_t              *token;          /* token marker */
    // 数据解析器
    msg_parse_t          parser;          /* message parser */
    msg_parse_result_t   result;          /* message parsing result */
    msg_fragment_t       fragment;        /* message fragment */
    msg_reply_t          reply;           /* gen message reply (example: ping) */
    msg_add_auth_t       add_auth;        /* add auth message when we forward msg */
    msg_routing_t        routing;         /* message routing */
    msg_forward_t        pre_req_forward; /* message pre-forward */
    msg_forward_t        pre_rsp_forward; /* message post-forward */
    msg_sizecheck_t      size_check;      /* message length check */
    msg_coalesce_t       pre_coalesce;    /* message pre-coalesce */
    msg_coalesce_t       post_coalesce;   /* message post-coalesce */
    // 消息解析完毕后设置消息类型
    // 是 mget 还是 mset
    msg_type_t           type;            /* message type */
    struct array         *keys;           /* array of keypos, for req */
    uint8_t              *val_start;      /* value start */
    uint8_t              *val_end;        /* value end */
    uint32_t             vlen;            /* value length (memcache) */
    uint8_t              *end;            /* end marker (memcache) */
    int64_t              slowlog_stime;   /* if slowlog, start time */
    int64_t              slowlog_etime;   /* if slowlog, end time */
    uint8_t              *narg_start;     /* narg start (redis) */
    uint8_t              *narg_end;       /* narg end (redis) */
    uint32_t             narg;            /* # arguments (redis) */
    uint32_t             rnarg;           /* running # arg used by parsing fsa (redis) */  // 解析出来，命令行有几行
    uint32_t             rlen;            /* running length in parsing fsa (redis) */
    uint32_t             integer;         /* integer reply value (redis) */
    struct msg           *frag_owner;     /* owner of fragment message */
    uint32_t             nfrag;           /* # fragment */
    uint32_t             nfrag_done;      /* # fragment done */
    uint64_t             frag_id;         /* id of fragmented message */
    struct msg           **frag_seq;      /* sequence of fragment message, map from keys to fragments*/
    err_t                err;             /* errno on error? */
    unsigned             error:1;         /* error? */
    unsigned             ferror:1;        /* one or more fragments are in error? */
    unsigned             request:1;       /* request? or response? */
    unsigned             quit:1;          /* quit request? */
    unsigned             noreply:1;       /* noreply? */
    unsigned             noforward:1;     /* not need forward (example: ping) */
    unsigned             done:1;          /* done? */
    unsigned             fdone:1;         /* all fragments are done? */
    unsigned             swallow:1;       /* swallow response? */
    unsigned             redis:1;         /* redis? */
};

```

## mbuf 中用来保存请求或者响应内容的链表

msg 中用来保存请求 / 响应内容的链表，每个 mbuf 大小默认是 16K, 可以配置，范围在 512B - 64K 之间
```
struct mbuf {
    uint32_t           magic;   /* mbuf magic (const) */
    STAILQ_ENTRY(mbuf) next;    /* next mbuf */ // 单链表指向的下一块 buf 区域
    uint8_t            *pos;    /* read marker */  // 读到哪里
    uint8_t            *last;   /* write marker */  // 写到哪里
    uint8_t            *start;  /* start of buffer (const) */  // 开始
    uint8_t            *end;    /* end of buffer (const) */    // 结束
};
// 内存池的头部
STAILQ_HEAD(mhdr, mbuf);   /*mhdr 是 mbuf 单向队列的队列头部*/
```

