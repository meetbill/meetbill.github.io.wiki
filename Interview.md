# 20180126
## 一面
> * 项目相关
>   * zabbix 组件
>     * [需要说出组件作用，主要 server 中各个进程的作用](https://github.com/BillWang139967/zabbix_install/wiki/zabbix_server)
>   * 如何评价一个监控的服务是比较好的
> * shell 相关
>   * `$$ $! $? $* $@ $# $0` 等[特殊变量](https://github.com/BillWang139967/op_practice_book/blob/master/doc/Linux/shell.md#22-bash-%E4%B8%AD%E7%9A%84%E5%8F%98%E9%87%8F)含义
>   * `双引号 和 单引号区别`
>   * `$xx 和 ${xx} 区别`
>   * 父进程传递个子进程的变量，子进程变量改变后，父进程是否改变
>   * fork[就是程序里直接调用另外一个脚本],exec,source的区别
> * python(算法) 相关
>   * [排序](https://github.com/BillWang139967/op_practice_book/wiki/algorithm) 
> * docker 相关
>   * [docker 中网络模式](https://github.com/BillWang139967/op_practice_book/blob/master/doc/cloud/docker.md#docker-%E7%BD%91%E7%BB%9C)
>   * docker 为什么会比虚拟机的启动速度快
## 二面
> * [openstack 组件](https://github.com/BillWang139967/openstack_install/wiki/doc_create_vm)
> * redis
>   * redis 高可用
> * python(算法)相关
>   * 启动3个线程，将[1,2,3,4,5,6]依次输出---[程序](https://github.com/BillWang139967/op_practice_book/wiki/algorithm)
>   * ascii多少个字符？一个屏幕的字符串，写出程序找出不属于ascii里面的字符(ascii 占用的是一个字节，，比大小就可以)
>   * 写程序去掉一个字符串中的“AB”(考虑下ABABAB，AAABBB)，仅循环一次(O(n))
> * 常见操作
>   * 两个系统进行迁移，即A系统要迁移到B系统，要考虑的事情
## 三面
> * 程序
>   * 两个 500G 的日志文件，在内存为 8G 的机器上，通过程序实现 diff 的功能