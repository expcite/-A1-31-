# EdgeHybrid 园区边缘设备混合安全通信

2026 年全国密码技术竞赛 A1-31 软件设计作品，版本 [interactive-v1.8.0-phone28](VERSION)。

EdgeHybrid 在网关与边缘设备之间建立安全通道，用于上报温度和调整采样间隔。设备与网关通过 SM2 双向认证，混合模式结合 SM2 与 ML-KEM-768 建立密钥，业务记录由 SM4-GCM 保护。工作台可以连接 20 台模拟设备，也可以单独接入一台 Android 手机。

[作品设计报告 PDF](report/作品设计报告.pdf) · [手机演示视频](demo/IMG_1445.MP4) · [实机记录与测试](verification/phone_v28/README.md) · [手机部署](docs/PHONE_DEMO.md)

## 从一次控制操作看系统如何工作

网关把控制指令写入连接后，设备可能还没有处理它。手机先更新定时器，再通过安全通道返回回执。网关核对设备、当前会话、操作编号、应用结果和实际生效值，核对通过后才显示确认。超时的操作保留为未确认，符合条件的迟到回执会单独标记。

[网关日志](verification/phone_v28/clean_deployment/gateway_events_snapshot.jsonl)中的事件 21、23、24 分别记录了同一操作的排队、写出和确认。手机另行调度手电筒提示，实际亮灯可在[视频第 48 秒附近](demo/README.md)查看。

## 报告阅读顺序

页码按 PDF 文件顺序计算，封面计第 1 页。报告沿用 2026 年 10 月 21 日提交的 54 页版本。

| 关注的问题 | PDF 页码 | 对应材料 |
| --- | --- | --- |
| 赛题要求与设计选择 | 5–10 | [题目要求与实现映射](docs/REQUIREMENTS.md) |
| 身份认证和混合建钥 | 14–18 | [握手实现](internal/handshake/) |
| 遥测验收与控制回执 | 19 | [设备处理](internal/app/messages.go) · [网关核验](internal/live/dispatch.go) |
| 性能指标及测量范围 | 28–40 | [历史验收记录](verification/submission_v26/) |
| 手机实机验证 | 43–45 | [截图、日志和录像说明](verification/phone_v28/README.md) |
| 结论与后续工作 | 48 | [可编辑报告](report/作品设计报告_可编辑.html) · [引用映射](report/REFERENCE_MAP_v17.json) |

正式性能样本来自历史批次。手机联调用于检查跨设备通信、温度上报和间隔控制，不能用来推算手机吞吐量或 20 台实体设备的性能。历史原始实验随竞赛支撑包的 `baseline_v26.zip` 交付。

## 本地测试与构建

以下命令在仓库根目录的 Windows PowerShell 中运行。复核环境使用 Go 1.27.2 和 Python 3.12。依赖见 [go.mod](go.mod) 和 [go.sum](go.sum)。首次使用先运行 `go mod download` 准备依赖。已备好缓存时，可按下面的方式离线运行。

```powershell
$env:GOTOOLCHAIN = 'local'
$env:GOPROXY = 'off'
go test -mod=readonly ./... -count=1
```

只检查控制确认流程，可使用[四项定向测试](verification/phone_v28/README.md#控制确认测试)。构建电脑端程序时，请指定两个尚不存在的目录。以下命令把程序与构建记录分开放在仓库外。

```powershell
python -X utf8 -B scripts/backend_build.py --out ../EdgeHybrid-PC --evidence ../EdgeHybrid-PC-logs --version interactive-v1.8.0-phone28
```

构建脚本从 PATH 查找 Go，也可通过环境变量 `GO` 指定。输出包括 `EdgeHybridInteractive.exe`、`build_info.json` 和源码清单。要生成含首次配对工具的完整手机部署包，请按[Android 部署说明](docs/PHONE_DEMO.md)操作。

工作台详情页展示设备容量、操作时间线和过期状态。安装 Node.js 后可单独检查页面的数据展示逻辑。

```powershell
node scripts/detail_presenter_test.mjs --assets internal/console/assets
```

## 目录与使用范围

- [cmd](cmd/) 包含程序入口。[internal](internal/) 包含通信实现、网关、设备和工作台。
- [docs](docs/) 包含[工作台架构](docs/INTERACTIVE_ARCHITECTURE.md)、[本机 API](docs/INTERACTIVE_API.md) 和部署说明。[scripts](scripts/) 包含构建与验证脚本。
- [交付说明](GITHUB_UPLOAD.md)记录发布范围与构建差异。仓库保留源码、报告和验证资料，运行程序随竞赛支撑包交付。请勿提交本机生成的配对包、私钥或登录凭据。
- 源码使用范围见[授权声明](LICENSE.txt)和[第三方组件声明](THIRD_PARTY_NOTICES.md)。
