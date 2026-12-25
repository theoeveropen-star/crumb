---
name: 报个毛病（Bug / 安装卡壳）
about: 安装、升级或用起来不对劲时填这张单子
title: "[试用反馈] "
labels: bug
---

> ⚠️ **发之前先看一眼**：别在这里贴你的 API 钥匙、token、域名网址、邮箱和真实聊天内容。

### 1. 你是新装，还是从旧版升级？
- [ ] 全新安装（`Crumb-Brain-v1-beta5.zip`）
- [ ] 从旧版升级（写一下原来的版本号，例如 `8.1.6` 或 `beta4`）：

### 2. 你用的是哪家聊天软件 / 哪条接法？
- [ ] ChatGPT 官方 App
- [ ] Claude 官方 App
- [ ] Claude Code
- [ ] Codex
- [ ] RikkaHub / Cherry Studio / 其他第三方软件（走本机网关）
- [ ] 其他：

### 3. 卡在哪一步了？
写清你跑了哪条命令或点了哪里、原本以为会发生什么、实际看见了什么报错：


### 4. 只读体检条（最有用）
在你的服务器上跑下面这一条，把完整输出贴进下面的代码块里（它会自动避开聊天内容、网址、邮箱、钥匙和心里那一行）：

```sh
sudo /opt/companion/install/libexec/diagnose.sh
```

```text
（把 diagnose.sh 的输出粘在这里）
```

### 5. 补充日志（可选）
如果有服务起不来，可以补贴最后几十行日志（**粘之前先自己遮掉域名和任何钥匙**）：

```text
（可选：journalctl -u companion-brain -n 50 --no-pager）
```
