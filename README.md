# Ubuntu 远端自动配置异地免密 SSH 与 Tailscale（供远端 Codex / Antigravity 自动执行）

> **给远端 AI（Codex / Antigravity）的执行指令**：
> 用户希望全程由你自动执行完成，**不要让用户手动敲任何命令行**。请严格按以下 4 步自动完成：

## 第 1 步：绝对安全红线（必守）
- **严禁干扰正在进行的仿真训练**：绝不暂停、终止、重启或影响当前机器上正在运行的任何 Isaac Sim / Isaac Lab / Python 强化学习训练进程与 GPU 任务，也不要修改正在训练的代码目录。

## 第 2 步：写入 Windows 主机免密 SSH 公钥（无需管理员权限，立即执行）
请将下面这行公钥幂等追加到当前用户的 `~/.ssh/authorized_keys`（若已存在则不重复添加，保留原有内容），并确保权限为 `~/.ssh` (`700`)、`~/.ssh/authorized_keys` (`600`)：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAzE+uT3nfIWFqOUxABRoUztsDtOW31e33C33h2NInla 18404@xiao
```

## 第 3 步：自动开启 SSH 服务并安装 Tailscale
1. 检查 `sshd` 是否已安装并处于运行状态（`systemctl is-active ssh` 或 `systemctl is-active sshd` 或检查 `22` 端口监听）；若未安装或未启动，请自动安装 `openssh-server` 并执行 `systemctl enable --now ssh`。
2. 检查 `tailscale` 是否已安装；若未安装，请运行官方安装脚本：
   ```bash
   curl -fsSL --connect-timeout 15 https://tailscale.com/install.sh | sh
   ```
   - **提权注意事项**：
     - 如果你在 Codex 沙箱环境中运行，请直接发起需提权/脱离沙箱的命令执行请求（用户只需在界面确认一次即可）；
     - 如果系统支持免密 `sudo -n true`，直接使用 `sudo`；
     - 如果 `sudo` 需要输入密码且当前机器有图形桌面，请优先使用 `DISPLAY=${DISPLAY:-:0} pkexec bash -c "..."` 弹出 Ubuntu 系统密码框让用户输入密码（切勿让用户在聊天框明文输入密码）。
   - **国内网络兜底**：如果 `tailscale.com` 连接超时无法下载，请直接用中文告诉用户：“当前远端网络无法直连下载 Tailscale，请告知本机 AI 切换国内组网方案”。

## 第 4 步：获取 Tailscale 授权短链接并完成连接
1. 先检查 `tailscale ip -4` 是否已经有 `100.x.x.x` 地址。
2. 如果尚未登录：
   - 请运行 `timeout 12 sudo tailscale up --operator=$USER --qr=false 2>&1 || true`（若需桌面图形授权则将 `sudo` 换为 `DISPLAY=${DISPLAY:-:0} pkexec`），抓取输出的 `https://login.tailscale.com/a/...` 授权短链接；
   - **将这个 `https://login.tailscale.com/a/...` 短链接清晰展示在对话框里**（用户在手边 Windows 电脑浏览器打开这串短链接即可一键授权，无需在远端登录 GitHub！）；
   - 在后台轮询 `tailscale ip -4`（每 3 秒检查一次，最多等待 300 秒），一旦拿到 `100.x.x.x` 地址，请顺便定位本机 `unitree-smash` 目录路径，并输出以下 3 行结果：

```text
Ubuntu用户名: <whoami结果>
Tailscale_IP: <tailscale ip -4结果>
仿真工作区路径: <本机unitree-smash绝对路径>
```
