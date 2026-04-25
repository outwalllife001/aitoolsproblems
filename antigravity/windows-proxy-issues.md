# Antigravity Windows 代理问题排查

> 适用版本：Antigravity v1.104.0+ | 平台：Windows 10/11 | 环境：存在 HTTP 代理

## 问题一：登录时浏览器授权成功，但本地无反应

### 症状

- 点击 "Sign in with Google" 后浏览器弹出
- 浏览器中完成 Google 账号授权，页面显示成功
- Antigravity 窗口无反应，主页面持续提示登录

### 根因

OAuth 登录分两步，走两个不同的代理配置：

```
① 浏览器打开 Google 授权页  →  使用 Windows 系统代理（WinINET）
② 回调后兑换 Access Token  →  使用环境变量 HTTP_PROXY / HTTPS_PROXY (Node.js 运行时)
```

如果系统代理和 `HTTP_PROXY` 指向不同端口，① 成功但 ② 失败，token 永远换不到。

### 诊断

打开日志目录：
```
%APPDATA%\Antigravity\logs\<最新时间戳>\auth.log
```

寻找关键错误：
```
[OAuth] Token exchange failed: connect ECONNREFUSED 127.0.0.1:XXXXX
```

上例中 `XXXXX` 端口没有代理服务在监听，说明环境变量指向了错误端口。

### 验证三层代理

```powershell
# 1. Windows 系统代理
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select ProxyServer, ProxyEnable

# 2. 环境变量（Antigravity Node.js 运行时用这个）
[Environment]::GetEnvironmentVariable('HTTPS_PROXY', 'User')
[Environment]::GetEnvironmentVariable('HTTP_PROXY', 'User')

# 3. WinHTTP 代理（系统服务用）
netsh winhttp show proxy
```

### 修复

确保环境变量端口与系统代理一致：

```powershell
[Environment]::SetEnvironmentVariable('HTTP_PROXY', 'http://127.0.0.1:<实际端口>', 'User')
[Environment]::SetEnvironmentVariable('HTTPS_PROXY', 'http://127.0.0.1:<实际端口>', 'User')
```

修改后需重启 Antigravity（完全退出后重新打开）。

---

## 问题二：登录成功后，模型一直 Loading 无输出

### 症状

- 已成功登录（可看到编辑器主界面）
- 向 AI 提问后，显示思考动画但永远不输出结果
- 不报错，只是无限 loading

### 根因

Antigravity 的架构包含两个网络进程：

| 进程 | 语言 | 用途 | 代理行为 |
|------|------|------|---------|
| Electron 主进程 | Node.js | HTTP API 调用（模型列表、用户信息等） | 读 `HTTP_PROXY` 环境变量 |
| Go 语言服务器 | Go (编译二进制) | gRPC 流式调用（实际模型推理） | **不读环境变量，直连 Google IP** |

短请求（模型列表、用户信息）通过 Electron 进程发出 → 走代理 → 成功。
长连接（模型聊天 gRPC 流）通过 Go 二进制发出 → 直连 Google IP → 被墙 → 永远 loading。

### 诊断

```powershell
# 找到 Go 语言服务器进程 PID
Get-Process -Name 'language_server_windows_x64'

# 查看其出站连接
Get-NetTCPConnection -OwningProcess <PID> | Where RemoteAddress -ne '127.0.0.1'
```

如果看到大量 `SynSent` 状态连接到境外 IP（如 `142.250.x.x:443`），说明二进制在直连 Google，完全绕过了代理。

### 验证代理本身是否可达

```bash
curl -v --proxy http://127.0.0.1:<代理端口> https://cloudcode-pa.googleapis.com
```

如果 `HTTP/1.1 200 Connection established` 出现，说明代理能通 Google，问题出在 Go 二进制不认代理。

### 修复

Go 编译的二进制不会读取 `HTTP_PROXY` 环境变量（或其 gRPC 库自定义了 dialer）。需要**网络层拦截**——即 TUN 模式。

**方案一：Clash Verge / Mihomo Party 开启 TUN**

1. 打开代理客户端设置
2. 找到 "TUN 模式" / "虚拟网卡" 选项
3. 开启 TUN 模式
4. 确保 TUN 的 `auto-route` 为 true
5. 重启 Antigravity

TUN 在内核网络栈层面拦截所有流量，不论进程用什么语言和库都能走代理。

**方案二：Proxifier（需额外安装）**

对 `language_server_windows_x64.exe` 单独配置强制代理规则：
```
目标：language_server_windows_x64.exe
动作：通过代理 127.0.0.1:<端口> (SOCKS5/HTTP)
```

---

## 通用排查流程

```
1. 看日志 (auth.log, main.log, ls-main.log)
       ↓
2. 检查三层代理端口是否一致
   系统代理 = 环境变量 = 实际代理监听端口？
       ↓
3. netstat 找出站连接状态
   SynSent = 直连被墙 → 需要 TUN/Proxifier
   连接到 127.0.0.1:正确端口 = 走了代理
   连接到 127.0.0.1:错误端口 = 代理配置错误
       ↓
4. curl --proxy 逐域名验证连通性
       ↓
5. 根据进程语言判断是否需要 TUN
   Node.js/Python → 修环境变量通常能解决
   Go/Rust/C 编译二进制 → 大概率需要 TUN
```

## 关键文件路径

| 用途 | 路径 |
|------|------|
| Antigravity 日志 | `%APPDATA%\Antigravity\logs\<timestamp>\` |
| auth.log | OAuth 登录流程错误 |
| main.log | Electron 主进程网络错误 |
| ls-main.log | Go 语言服务器日志（gRPC/模型调用） |
| cloudcode.log | Google Cloud Code API 调用记录 |
| Mihomo/Clash 配置 | `%APPDATA%\mihomo-party\work\config.yaml` |
| Mihomo 日志 | `%APPDATA%\mihomo-party\logs\core-*.log` |
| Go 语言服务器 | `<Antigravity安装目录>\resources\app\extensions\antigravity\bin\language_server_windows_x64.exe` |

## 环境

- OS: Windows 10/11
- Antigravity: v1.104.0+
- 代理: Clash (Mihomo 核心), mixed-port 模式
- 网络环境: 需代理访问 Google 服务
