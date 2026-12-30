# Tailscale 远程访问与 Funnel 公网 HTTPS 配置指南

本文介绍如何在个人电脑上免费配置 **Tailscale**，让手机或外部设备在外网稳定访问电脑上的本地服务。方案全程**免费（\$0）**、**无需购买域名或云服务器**、**自动签发受信任 HTTPS 证书**，并支持**开机自启持久化**。

---

## 一、两种远程访问模式怎么选？

Tailscale 提供两种访问方式，可按需选择或同时使用：

| 对比维度 | 模式 A：Tailscale 私有加密内网（更安全） | 模式 B：Tailscale Funnel 公网 HTTPS（更省事） |
| :--- | :--- | :--- |
| **手机端是否需要装 App** | 需要安装 Tailscale App 并登录同一账号 | **不需要**，直接用 HTTPS 网址访问 |
| **公网可见性** | 仅你本人登录的设备可见，外人完全扫不到 | 公网 HTTPS 可访问（**服务端务必开启鉴权**） |
| **HTTPS 证书** | 可选（也可直连内网 IP） | 自动签发并续期 Let's Encrypt 受信任证书 |
| **支持端口** | 任意本地端口 | 仅支持 `443`、`8443`、`10000` 三个公网 HTTPS 端口 |
| **适用场景** | 仅个人手机/笔记本远程连回家 | 手机免挂 Tailscale 直连、第三方 Webhook / HTTPS 回调 |

---

## 二、电脑端安装与登录 Tailscale

### 1. 安装客户端
- **Windows（推荐 `winget` 一键安装）**：
  ```powershell
  winget install --id Tailscale.Tailscale -e
  ```
  或前往官网下载安装包：https://tailscale.com/download
- **macOS / Linux**：按官网对应系统说明安装即可。

安装完成后，Windows 会自动注册名为 `Tailscale` 的系统服务，且默认启动类型为 **Automatic（开机自动启动）**。

### 2. 登录并连接本机
1. 打开电脑右下角系统托盘里的 **Tailscale 图标** → 点击 **Log in（登录）**。
2. 在弹出的浏览器中使用 Google / GitHub / Microsoft 等账号免费登录，点击 **Connect** 将当前电脑加入你的 Tailnet。
3. 在终端验证连接状态与系统分配的专属域名：
   ```powershell
   tailscale status
   ```
   若已连接成功，你的设备会获得一个永久不变的专属域名，格式类似：
   ```text
   your-device.tailxxxx.ts.net
   ```

---

## 三、配置模式 A：私有加密内网访问（不暴露公网）

如果只需要你自己的手机在外网安全访问电脑，不想把任何端口暴露到公网，做到这一步就够了：

1. 在手机上安装 **Tailscale** App（Android / iOS），登录**与电脑相同的账号**并开启连接开关。
2. 在手机上查看电脑的 Tailscale 内网 IP（`100.x.y.z`）或 MagicDNS 域名 `your-device.tailxxxx.ts.net`。
3. 直接在手机客户端填写 `http://100.x.y.z:<本地端口>` 或 `http://your-device.tailxxxx.ts.net:<本地端口>` 即可跨网加密直连。

---

## 四、配置模式 B：Tailscale Funnel 永久公网 HTTPS 映射

如果希望手机无需常驻 Tailscale App，直接通过标准 HTTPS 地址远程访问本机服务，可开启 **Funnel**：

### 1. 绑定本地端口（持久化后台生效）
假设你的本地服务监听在 `127.0.0.1:8080`（请将 `8080` 替换为实际本地端口）：

```powershell
# 映射到默认公网 HTTPS 443 端口：https://your-device.tailxxxx.ts.net
tailscale funnel --bg 8080
```

- **首次启用提示**：新账号第一次执行该命令时，终端通常会输出类似下面的提示：
  ```text
  Funnel is not enabled on your tailnet.
  To enable, visit:
           https://login.tailscale.com/f/funnel?node=<node-id>
  ```
  在浏览器中打开该链接，点击 **Enable Funnel**（若提示启用 **HTTPS Certificates / MagicDNS** 一并点击确认），完成后**重新执行一次** `tailscale funnel --bg 8080` 即可。

### 2. 多服务共存（复用 `8443` / `10000` 端口）
Tailscale Funnel 允许同一台电脑同时开放 **`443`、`8443`、`10000`** 三个公网 HTTPS 端口，互不冲突。例如：

```powershell
# 服务 1 绑定默认 443 端口 -> https://your-device.tailxxxx.ts.net
tailscale funnel --bg --https=443 3000

# 服务 2 绑定 8443 端口 -> https://your-device.tailxxxx.ts.net:8443
tailscale funnel --bg --https=8443 8080

# 服务 3 绑定 10000 端口 -> https://your-device.tailxxxx.ts.net:10000
tailscale funnel --bg --https=10000 9000
```

### 3. 查看当前映射状态
```powershell
tailscale funnel status
```
正常输出示例：
```text
# Funnel on:
#     - https://your-device.tailxxxx.ts.net:8443

https://your-device.tailxxxx.ts.net:8443 (Funnel on)
|-- / proxy http://127.0.0.1:8080
```

> **持久化说明**：带上 `--bg` 参数后，Funnel 规则会持久化保存在本机 Tailscale 状态中。电脑重启后 `Tailscale` 系统服务会自动拉起并恢复该映射，**不需要每次开机重新执行命令**（只需确保你自己的本地业务服务也已随开机启动即可）。

---

## 五、常用管理与关闭命令

- **关闭指定公网端口的 Funnel 映射**（不影响其他端口）：
  ```powershell
  tailscale funnel --https=443 off
  tailscale funnel --https=8443 off
  tailscale funnel --https=10000 off
  ```
- **一键清空所有 Funnel / Serve 规则**：
  ```powershell
  tailscale funnel reset
  ```
- **检查 Windows 下 Tailscale 开机自启服务状态**：
  ```powershell
  Get-Service Tailscale | Select-Object Name, Status, StartType
  ```
  `Status` 为 `Running`、`StartType` 为 `Automatic` 即表示开机常驻正常。

---

## 六、连通性测试与常见问题排查

### 1. 首次访问 HTTPS 域名失败或超时
- 首次访问新启用的 `*.ts.net` Funnel 地址时，Tailscale 会实时向 Let's Encrypt 申请 SSL 证书，通常需要等待 **5～15 秒**，稍后重试即可，之后证书会自动缓存与续期。

### 2. Windows PowerShell 5.1 测试报错 `An unexpected error occurred on a send`
- Windows 自带的 PowerShell 5.1 `Invoke-RestMethod` 默认采用旧版 TLS 协议，与 Tailscale Funnel 要求的现代 TLS 1.2/1.3 握手失败。
- 请改用**浏览器直接访问**、`curl.exe https://your-device.tailxxxx.ts.net:8443` 或 Node.js / PowerShell 7 测试，不要误判为隧道故障。

### 3. 本机开启代理 / VPN 时的注意事项
- **系统代理模式**：通常不会影响 Tailscale 正常工作。
- **全局 TUN / 虚拟网卡模式**：如果发现 Tailscale 连接变慢、频繁掉线或无法直连，请在代理软件的分流规则中将 `tailscale.com`、`*.ts.net` 及 Tailscale 进程设为**直连（DIRECT）**，或切回系统代理模式。

### 4. 安全建议（重要）
- **开启 Funnel = 端口暴露在公网**：务必确保被映射的本地服务本身具备**强密钥、Token 或登录鉴权**，严禁将无密码的本地管理后台、数据库或高危接口直接通过 Funnel 暴露给公网。
- 临时调试用的端口在测试结束后，请顺手执行 `tailscale funnel --https=<端口> off` 关闭。
- 若仅限本人使用且不需要第三方公网回调，优先选择**模式 A（私有加密内网）**。
