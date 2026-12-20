# Platform 1.0 · 让旧手机接手本地推理

一台电脑管理多部 Android 手机。打开浏览器就能看节点心跳、分发模型、启动服务，并通过统一网关调用各台设备的推理服务。

*Turn spare Android phones into a local inference fleet with Rust, React and Termux.*

## 先接入两台模拟设备

准备 Git、Node.js 22 或 24 和 Rust 稳定工具链。Windows 还需安装 MSVC C++ 构建工具。先构建控制台，再从仓库根目录启动。

```bash
git clone https://github.com/honny2025/platform1.0-public.git
cd platform1.0-public
npm --prefix web ci
npm --prefix web run build
```

| 系统 | 启动 | 停止 |
|---|---|---|
| Windows PowerShell | `.\start_all.ps1` | `.\stop_all.ps1` |
| Linux / macOS | `bash start_all.sh` | `bash stop_all.sh` |

首次启动会编译 Rust 服务端和节点。打开 [本机控制台](http://127.0.0.1:8000)，确认两个模拟节点在线。若打不开，先检查[健康接口](http://127.0.0.1:8000/api/v1/system/health)。

## 从模拟节点到真实手机

- [服务端](server-rust/)默认监听回环地址。仅在可信局域网中配置实际监听地址，并使防火墙仅允许预期设备接入。
- [Termux Agent](node-agent/) 使用 Python。在手机上安装依赖，设置 `config.toml` 中的 `platform_url`，并为服务端和手机配置一致的私有令牌。不要使用仓库内的本地演示值接入真实网络。
- 在[控制台](web/src/)查看心跳、温度和电量。模型权重和推理运行时需另外准备。各台手机独立加载模型，模拟节点不代表真机性能。

[模拟节点源码](node-agent-rust/) · [服务端测试](server-rust/src/)

```bash
cargo test --locked --manifest-path server-rust/Cargo.toml
cargo test --locked --manifest-path node-agent-rust/Cargo.toml
```

## 系列项目

[1.0 局域网集群](https://github.com/honny2025/platform1.0-public) · [2.0 模型评测](https://github.com/honny2025/platform-2.0-public) · [3.0 云端管理](https://github.com/honny2025/platform3.0-public)

本仓库为独立源码版。请勿提交本地配置、密钥、设备记录或未脱敏日志。欢迎通过 Issues 分享可复现的测试步骤。

[MIT License](LICENSE)
