# 构建、测试和恢复

## 构建

在仓库根目录运行 `make -j4`。动态库和静态库位于 `build/host/lib/`。ARM 交叉编译需指定与目标 libc、位数和浮点 ABI 匹配的工具链。

```sh
ARM_CC=/path/to/arm-linux-gnueabi-gcc ./build.sh arm-lib
ARM_CC=/path/to/arm-linux-gnueabi-gcc ./build.sh arm-ci
```

## 常用参数

| 变量 | 设置 |
|---|---|
| MLEAK_POINTER_MODE | shadow 保留底层分配器返回的地址，用独立记录保存元数据 |
| MLEAK_WEB | 设为 1 开启 Web |
| MLEAK_WEB_ADDR | 建议设为 127.0.0.1 |
| MLEAK_WEB_PORT | 选择空闲端口 |
| MLEAK_WEB_SAMPLE_INTERVAL_SEC | 正整数秒，默认 10 |
| MLEAK_HISTORY_FILE | 指定进程可写的独立文件，短周期测试优先选临时文件系统 |
| MLEAK_QUIET | 设为 1 抑制退出报告 |

## 验证

```sh
sh tests/run_safety.sh
node tests/regression_rate.js
```

第一组检查早期分配、信号、可用容量和历史写入失败保护。第二组使用 Node.js 检查增长速率。对目标程序可通过 `grep libmleak /proc/<PID>/maps` 核对库映射，再从 /api/stats 检查 PID。

## 结束诊断

保存历史和必要的快照。按原启动参数、环境和服务管理方式重启目标程序。核对进程唯一、库映射已消失、测试端口关闭，并运行一次业务健康检查。仅在获准的测试环境中运行主动申请并保留内存的示例。
