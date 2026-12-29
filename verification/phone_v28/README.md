# Android 实机记录与控制确认测试

[作品设计报告](../../report/作品设计报告.pdf)第 43–45 页展示了手机实机验证。页码按 PDF 文件顺序计算，封面计第 1 页。电脑端的 20 台设备为模拟设备，Android 实机记录来自单独接入的一台手机。

## 如何核对一次控制操作

打开[独立部署的网关日志](clean_deployment/gateway_events_snapshot.jsonl)，按操作编号前缀 `7ca85396` 检索。事件 21、23、24 的运行、设备 D001、会话及操作编号相同。

| 事件 | 记录 | 这一步能确认什么 |
| --- | --- | --- |
| 21 | `queued` | 请求进入队列。相邻的事件 22 只记录 HTTP 响应。 |
| 23 | `control_write_result` | 网关已完成本地写出，尚需核验设备回执。 |
| 24 | `confirmed` | 网关已核验回执，确认设备软件应用了采样间隔。 |

这份日志包含 42 次电池温度验收，读数均为 27 ℃，以及一次控制确认。日志未写出目标间隔，不能从中读出指令设置了多少秒。手机在写出回执后才安排灯光提示，网关确认的对象是采样设置。去重记录保存在当前会话中，不保证设备重启后操作只执行一次。

可依次查看[手机定时器与灯光调度](../../internal/phone/client.go)、[设备控制处理](../../internal/app/messages.go)、[网关发送与超时](../../internal/live/commands.go)和[回执核验](../../internal/live/dispatch.go)。

## 怎样区分不同运行的证据

| 资料 | 可核对的现象 |
| --- | --- |
| [图 3.2 电脑端](media_completion/report_figures/fig-3-2.jpg) | 工作台确认 5 秒设置。 |
| [图 3.3 手机端](media_completion/report_figures/fig-3-3.jpg) | 终端显示 10 秒指令及回执写出。 |
| [演示视频](../../demo/IMG_1445.MP4)和[关键帧](media_completion/video_keyframes/) | 录像展示一次控制。约第 48 秒亮灯，随后熄灭。 |
| [重复设置观察](clean_deployment/USER_TORCH_OBSERVATION.json) | 记录了重复亮灯的现场反馈，未记录确切次数。 |

两张截图与独立部署日志不能合并为同一条指令的记录。截图和视频来自不同运行，详见[媒体核对说明](media_completion/README.md)。早期验收记录内的待录像状态保留原样，后续补录情况见[媒体完成记录](MEDIA_COMPLETION.json)。

比赛期间的实机测试与最终提交使用不同的构建清单。[构建对照](BUILD_PROVENANCE_COMPARISON.json)记录了手机文档和发布脚本的变化，Go 实现和依赖保持一致。实机日志归属于当时的测试构建。

## 控制确认测试

在仓库根目录准备好模块缓存后，可在 PowerShell 中运行以下命令。用例在本机运行，无需连接手机。

```powershell
$env:GOTOOLCHAIN = 'local'
$env:GOPROXY = 'off'
go test -mod=readonly ./internal/live -count=1 -run '^(TestControlTerminalRequestsOverRealTCP|TestDroppedAndLateEncryptedACK|TestTimerApplyFailureNoACK|TestBackendEncryptedOldACKCannotCrossReconnectedTCP)$' -timeout 90s -v
```

| 测试文件 | 检查内容 |
| --- | --- |
| [backend_ack_interleave_test.go](../../internal/live/backend_ack_interleave_test.go) | 重连前的旧回执不会确认新操作。 |
| [failure_test.go](../../internal/live/failure_test.go) | 回执超时后仍可按条件标记迟到确认。定时器更新失败时不返回成功结果。 |
| [session_queue_test.go](../../internal/live/session_queue_test.go) | 已结束的控制任务不会因再次进入队列而重新执行。 |

2026 年 12 月 29 日在 Windows amd64 上使用 Go 1.27.2 和 Node.js 24.21.0 复核，以上 4 项用例与 12 项详情页检查均通过。电脑端及 Android 部署包构建成功，压缩包与文件清单校验通过。详见[本地复核摘要](local_review_20261229.json)和[构建命令](../../README.md)。

本次本地复核未执行全量测试、手机重新部署或性能重测。文档属于构建清单的输入，文档更新后清单标识也会变化。历史测量及现场记录仍按原批次解释。
