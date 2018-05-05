## twemproxy 源码分析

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
