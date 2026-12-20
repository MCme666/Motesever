# MoteSever

基于 **Rust + React / TypeScript** 的 Minecraft 多实例开服管理器。后端负责版本解析、并发下载、实例隔离和 JVM 生命周期，Web 界面负责实例创建、控制台、配置与状态展示。

## 功能

- 十类服务端适配器：Vanilla、Paper、Purpur、Fabric、Forge、Leaves、Leaf、Pufferfish、Mohist、Magma。
- 官方元数据驱动版本选择：Mojang Piston Meta、PaperMC Fill v3、Fabric Meta、Forge Maven、Purpur API 等。
- Tokio 多线程运行时上的并发下载队列；单文件支持 HTTP Range 多连接分块，不支持时自动回退单流。
- 下载读超时、大小检查、SHA-256 / SHA-1 校验、JAR/ZIP 文件头识别、临时文件替换，避免把 HTML 错误页当作服务端。
- 每个实例拥有独立 UUID 目录、运行时、配置、日志和 JVM 进程。
- 启动、优雅 `stop`、超时终止、重启、重新安装和删除。
- Forge 安装器自动执行，并兼容现代 `win_args.txt` / `unix_args.txt` 与传统 JAR 启动。
- WebSocket 实时状态与控制台日志，辅以周期对账；支持单行服务器命令。
- 修改实例配置时保留 `server.properties` 中未接管的自定义项和注释。
- 实验性源单独标记；探测失败只结束当前任务，不阻塞其他实例。

## 环境要求

- Rust 1.85 或更新版本（开发验证使用 Rust 1.100）。
- Node.js 22 或更新版本与 npm。
- 运行服务端所需 Java。不同实例可配置不同的 `java_path`：旧版本通常需要 Java 8，1.18–1.20.4 通常需要 Java 17，1.20.5+ 通常需要 Java 21，新版本按元数据提示使用 Java 25。

## 开发运行

分别启动后端和前端开发服务器：

```powershell
cargo run
```

```powershell
npm.cmd --prefix web install
npm.cmd --prefix web run dev
```

访问 `http://127.0.0.1:5173`。Vite 会将 `/api`（包括 WebSocket）代理到 `http://127.0.0.1:8080`。

## 生产运行

```powershell
npm.cmd --prefix web install
npm.cmd --prefix web run build
cargo build --release --bin motesever
.\target\release\motesever.exe
```

访问 `http://127.0.0.1:8080`。Rust 服务直接托管 `web/dist`，生产环境不需要 Node.js。

### 启动参数

| 参数 | 环境变量 | 默认值 |
|---|---|---|
| `--host` | `MOTESEVER_HOST` | `127.0.0.1` |
| `--port` | `MOTESEVER_PORT` | `8080` |
| `--data-dir` | `MOTESEVER_DATA_DIR` | `data` |
| `--web-dir` | `MOTESEVER_WEB_DIR` | `web/dist` |
| `--download-jobs` | `MOTESEVER_DOWNLOAD_JOBS` | `3` |
| `--download-threads` | `MOTESEVER_DOWNLOAD_THREADS` | `4` |

下载任务数与单文件连接数均限制在 1–16。默认仅监听本机回环地址；如需暴露到局域网或公网，必须在反向代理中增加身份认证、TLS 与访问控制。

## 数据与隔离

```text
data/
└── instances/
    └── <UUID>/
        ├── instance.json       # 原子替换的持久化实例配置
        ├── logs/
        │   └── console.log     # stdout / stderr / 安装器日志
        └── runtime/            # 独立 JVM 工作目录
            ├── server.jar
            ├── eula.txt
            ├── server.properties
            ├── world*
            └── libraries/      # Forge 等核心生成
```

管理器重启后不会把无法接管的历史 PID 误报为运行中。被中断的安装会进入异常状态，可在界面中重试。重新安装核心保留世界与自定义文件；删除实例会永久删除对应 UUID 目录。

## API 摘要

- `GET /api/health`、`GET /api/system`
- `GET /api/server-types`
- `GET /api/versions?server_type=paper&include_experimental=false`
- `GET|POST /api/instances`
- `GET|PATCH|DELETE /api/instances/{id}`
- `POST /api/instances/{id}/start|stop|restart|reinstall`
- `GET /api/instances/{id}/logs?tail=300`
- `POST /api/instances/{id}/command`，JSON：`{"command":"list"}`
- `GET /api/events`（WebSocket）

错误统一为：

```json
{
  "error": {
    "code": "api_gate_denied",
    "message": "接口临时不可用，可稍后重试或换源",
    "retryable": true,
    "details": { "source": "example.org" }
  }
}
```

`api_gate_denied` 与 `rate_limited` 是不同契约，前端分别提示，不混为一谈。

## 验证

```powershell
cargo fmt --all -- --check
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
npm.cmd --prefix web test
npm.cmd --prefix web run build
```

Rust 测试包含本地 Range 分块下载、HTML 错误页识别、版本解析、配置合并、存储重载，以及使用模拟 Minecraft 进程的双实例隔离生命周期测试；不需要访问外部下载源。下载源页面的“探测可用版本”可用于检查本机到真实上游的网络情况。

## 说明

创建实例必须显式接受 [Minecraft EULA](https://aka.ms/MinecraftEULA)。实验性核心的稳定性由其上游项目决定；MoteSever 不会将镜像或第三方源的失败静默伪装成成功。
