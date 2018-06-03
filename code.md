## twemproxy 源码分析

### 代码文件
代码规模不大只有1w多行，而且功能划分的比较清晰，包括：

> * 事件处理：event/nc_epoll.c、event/nc_event.h、event/nc_evport.c、event/nc_kqueue.c
> * 各种Hash函数：hashkit/nc_crc16.c、hashkit/nc_crc32.c、hashkit/nc_fnv.c、hashkit/nc_hashkit.h、hashkit/nc_hsieh.c、hashkit/nc_jenkins.c、hashkit/nc_ketama.c、hashkit/nc_md5.c、hashkit/nc_modula.c、hashkit/nc_murmur.c、hashkit/nc_one_at_a_time.c、hashkit/nc_random.c
> * 协议：proto/nc_memcache.c、proto/nc_proto.h、proto/nc_redis.c
> * 自定义的数据类型：nc_array.c、nc_array.h、nc_string.c、nc_string.h
> * 网络通信相关：nc_connection.c、nc_connection.h、nc_client.c、nc_client.h、nc_proxy.c、nc_proxy.h
> * 信号处理：nc_signal.c、nc_signal.h
> * 关键数据结构和算法：nc_rbtree.h、nc_rbtree.c、nc_queue.h、nc_request.c、nc_response.c、nc_mbuf.c、nc_mbuf.h、nc_message.c、nc_message.h、nc_server.c、nc_server.h
> * 统计、日志和工具：nc_stats.c、nc_stats.h、nc_log.c、nc_log.h、nc_util.c、nc_util.h
> * 配置文件：nc_conf.c、nc_conf.h
> * 主程序：nc.c、nc_core.c、nc_core.h

Twemproxy 是以 c 语言编写的，其整体入口在 main 函数中。main 函数在 nc.c 文件中

```
int
main(int argc, char **argv)
{
    rstatus_t status;
    struct instance nci;

    nc_set_default_options(&nci);

    status = nc_get_options(argc, argv, &nci);
    if (status != NC_OK) {
        nc_show_usage();
        exit(1);
    }

    if (show_version) {
        log_stderr("This is nutcracker-%s" CRLF, NC_VERSION_STRING);
        if (show_help) {
            nc_show_usage();
        }

        if (describe_stats) {
            stats_describe();
        }

        exit(0);
    }

    if (test_conf) {
        if (!nc_test_conf(&nci)) {
            exit(1);
        }
        exit(0);
    }

    status = nc_pre_run(&nci);
    if (status != NC_OK) {
        nc_post_run(&nci);
        exit(1);
    }

    nc_run(&nci);

    nc_post_run(&nci);

    exit(1);
}
```


main 函数的整理流程非常清晰，包含以下几步：
> * 初始化 nci（instance 结构体）
> * 初始化 option，设置默认值
> * 从 argv 中获取 option，若 argv 有错误则调用 nc_show_usage() 打印使用帮助
> * 根据 argv，判断是否是：show_version、show_help、describe_stats 或者 test_conf，是则执行相应逻辑后退出
> * 依次调用 nc_pre_run()、nc_run() 和 nc_post_run()