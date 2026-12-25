# mleak · Linux 进程内存监控

mleak 在进程内跟踪堆分配，按地址记录大小、调用模块、线程和最后一次成功扩容的位置。可用 `LD_PRELOAD` 接入动态链接程序，也支持 ARM 交叉编译。Web 界面同时显示未释放字节、块数和进程 RSS。

![原生 Web 监控界面](docs/images/overview.png)

## 运行一个可验证的示例

在 Linux 上准备 GCC、Make 和 glibc，在项目根目录执行以下命令。

```sh
make -j4
run_dir=$(mktemp -d)
MLEAK_WEB=1 MLEAK_WEB_ADDR=127.0.0.1 MLEAK_WEB_PORT=18080 \
MLEAK_HISTORY_FILE="$run_dir/history.json" MLEAK_POINTER_MODE=shadow \
MLEAK_QUIET=1 LD_PRELOAD="$PWD/build/host/lib/libmleak.so" \
./build/host/bin/leaky_forever 1 2048
```

打开 [本机监控页面](http://127.0.0.1:18080/)。示例每秒申请并保留 2,048 字节，稳定后预计每分钟增长 120 KiB。点击“刷新块列表”对照分配大小和时间。按 Ctrl+C 停止示例。

![分配明细](docs/images/blocks.png)

## 接入业务程序

把示例命令的最后一行换成业务程序及其参数。动态库在启动时加载。每个实例使用独立端口、可写的历史文件和独立运行目录。Web 接口无鉴权，建议显式绑定回环地址。结束诊断时按原启动配置重启服务。

| 接口 | 用途 |
|---|---|
| `/api/stats` | 检查 PID、进程名、存活块数、未释放字节和 RSS |
| `/api/history` | 对照采样时间、当前会话和历史趋势 |
| `/api/blocks` | 检查原始分配及最后一次 realloc 的位置和线程 |

[排查方案与容量边界案例](docs/diagnosis.md) · [构建、验证和恢复](docs/usage.md)
