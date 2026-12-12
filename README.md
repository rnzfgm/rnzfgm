![rnzfgm · C++ / Embedded C / Agents](./scope.svg)

## 项目计划

### EdgePulse · 设备监控与故障分析

**设备离线前，温度真的升高了吗？** 用 C 模拟温度传感器，让 C++ 服务通过 Modbus TCP 采集读数并存入 SQLite。断网后，Agent 通过只读 MCP 工具核对最后一条读数和断线时间，区分温度异常与数据缺失。

### cpp-task-engine · 异步任务调度

采集任务塞满队列时，是等一等，还是拒绝新任务？用 C++ 实现有界队列和工作线程池，在相同负载下比较两种策略的排队时间和拒绝率。

### embedded-c-lab · 嵌入式 C 实验

把一帧串口数据拆成几段，让它跨过环形缓冲区末尾。先在电脑上验证能否完整还原，再模拟写入中途掉电，检查重启后能读回哪些记录。

## 源码阅读 · Fork

| 方向 | 阅读入口 |
| --- | --- |
| 数据采集 | [nanoMODBUS](https://github.com/rnzfgm/nanoMODBUS/blob/master/examples/linux/platform.h#L170-L213) 的分段读取与 [FlashDB](https://github.com/rnzfgm/FlashDB/blob/master/src/fdb_tsdb.c#L379-L435) 的满库处理 |
| 后台任务 | [cppq](https://github.com/rnzfgm/cppq/blob/master/cppq.hpp#L800-L870) 如何取出到期任务 |
| Agent 工具 | [cpp-mcp](https://github.com/rnzfgm/cpp-mcp/blob/main/src/mcp_sse_client.cpp#L140-L153) 如何设置客户端超时 |
