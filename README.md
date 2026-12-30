# DSH 远程控制 · 发布与更新通道

本仓库仅用于分发编译好的 Android 安装包（APK）、桌面端插件更新包与配置文档，**不含项目源代码**。

## 使用说明

- 最新安装包请前往右侧 **Releases** 页面下载 `dsh-mobile-remote.apk`。
- 已安装用户可直接在 App 的 **设置 → 在线更新 → 检查更新** 中一键更新手机端与电脑插件。

## Tailscale 远程访问配置说明

推荐使用免费个人版 **Tailscale** 实现手机在外网安全访问本机服务（支持**私有加密内网直连**或 **Funnel 免费永久公网 HTTPS 域名**，免买域名、免公网服务器、自动签发受信任 SSL 证书、重启电脑自动恢复）。

快速步骤概览：
1. **电脑端安装并登录 Tailscale**：Windows 可运行 `winget install --id Tailscale.Tailscale -e`，在右下角系统托盘登录免费账号。
2. **开启 Funnel 公网 HTTPS 映射**（如需手机免装 Tailscale 直接通过 HTTPS 访问）：
   ```powershell
   # 将本机服务端口（示例 8080，请替换为实际本地端口）持久化映射到公网 HTTPS
   tailscale funnel --bg 8080
   ```
   - 首次执行若提示未启用 Funnel，打开命令行给出的官方确认链接并点击 **Enable Funnel**，随后重新执行上述命令即可。
   - 若同时映射多个本地服务，可使用 `--https=8443` 或 `--https=10000` 端口（如 `tailscale funnel --bg --https=8443 8080`）。
3. **查看永久 HTTPS 地址与状态**：运行 `tailscale funnel status`，把得到的 `https://<your-device>.<your-tailnet>.ts.net`（或带 `:8443` / `:10000` 端口）填入手机端即可。

> 完整图文步骤、私有内网模式对比、开机自启核查、代理/VPN 排障与安全建议，请查看详细文档：**[docs/tailscale-setup.md](./docs/tailscale-setup.md)**。
