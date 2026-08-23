# Loresis

Loresis 是一个 AI RPG / RP Story 创作软件。

你可以导入喜欢的角色卡，或从一个想法开始创建世界，让 AI 角色、故事状态和长期记忆持续发展成一段完整故事。

**当前版本：`0.1.3`**

[下载最新版本](../../releases/latest) · [查看新手教程](https://zhuoming2026.github.io/Loresis) · [隐私说明](PRIVACY.md) · [支持与反馈](SUPPORT.md) · [更新日志](CHANGELOG.md)

## Loresis 是什么

Loresis 面向喜欢角色扮演、AI RPG 和长篇故事创作的用户。

它把角色卡、世界设定、故事状态、记忆和 AI 写作整合到一个桌面应用中，让每一轮对话都成为故事的一部分。

## 核心体验

- 导入 SillyTavern / TavernAI 角色卡；
- 创建自己的世界、角色和故事规则；
- 进行持续的 AI 角色扮演；
- 让 AI 写作 Agent 推进剧情；
- 保存章节、状态和长期记忆；
- 重新生成回合并保持故事连续性；
- 使用自定义写手和写作风格；
- 在本地管理多个故事和会话。

## 开始使用

第一次使用建议直接阅读[新手教程](https://zhuoming2026.github.io/Loresis)。教程会带你完成模型配置、角色卡导入、创世、故事解析、开局和第一轮写作。

Loresis 支持两条主路径：

```text
导入角色卡 → 故事解析 → 选择开场/主角/写手 → 开始故事

创建世界 → 保存为故事 → 故事解析 → 选择开场/主角/写手 → 开始故事
```

## Docker 部署（可选）

Loresis 提供 Docker 镜像，适合 NAS、Linux 服务器或不想安装桌面版的场景。通过浏览器访问，数据保存在本地卷中。

**前置要求**：已安装 Docker（含 compose 插件）。

**快速开始**（一行命令，数据保存在 `~/loresis-data/`）：

```bash
docker run -d --name loresis -p 3000:3000 -v ~/loresis-data:/data \
  ghcr.io/zhuoming2026/loresis:latest
```

然后打开 http://localhost:3000 ，首次进入设置页填写模型配置即可使用。

**使用 compose**（便于升级与管理，无需准备任何文件）：

```bash
mkdir loresis && cd loresis
# 下载 [compose.yaml](compose.yaml)（右键另存到当前目录）
docker compose up -d
```

启动后打开 http://localhost:3000 ，首次进入设置页填写模型配置即可使用（配置自动保存到数据卷，重启不丢）。需要自定义模型服务商时，可参考 [.env.example](.env.example) 用环境变量覆盖。

**升级**：`docker compose pull && docker compose up -d`（或 `docker pull` + `docker rm -f` + 重新 `docker run`）。数据在卷中，升级不丢。

**数据备份**：备份数据目录（如 `~/loresis-data/`）即可，角色卡、故事、会话与模型配置都在其中。

> 安全提示：Loresis 没有内置登录鉴权。请仅在受信任的局域网中使用，不要直接把端口暴露到公网；如需远程访问，建议通过反向代理（如 Caddy、nginx）加 basic auth，或使用 Tailscale 等私有网络。

## 支持的内容

- PNG、WebP、JPEG、JSON 角色卡；
- Markdown 世界书；
- SillyTavern 写手预设；
- 自定义主角模板、写手和快速提示词。

## 数据与隐私

角色卡、故事、会话和设置保存在本地。只有你配置的模型请求会发送到对应的模型服务商。

Loresis 不提供托管式故事账号，也不会自动上传你的本地故事数据。请定期备份 Loresis 的用户数据目录。

完整说明见[隐私说明](PRIVACY.md)。

## FAQ

### 我需要什么模型？

你需要配置一个兼容 OpenAI API 格式的模型服务。模型选择取决于你的写作需求和服务商。

### 可以离线使用吗？

本地界面和本地数据可以使用，但 AI 生成需要网络和可用的模型服务。

### 支持我的 SillyTavern 角色卡吗？

Loresis 会尽量兼容常见角色卡格式。复杂的 MVU、脚本、HTML 或自定义扩展可能需要单独验证。

### Loresis 是开源软件吗？

不是。Loresis 是闭源专有软件，公开仓库只提供发行说明、教程入口和二进制安装包。

### 可以商业使用吗？

当前版本仅允许个人、非商业使用。禁止销售、出租、转售、商业集成、SaaS/API 化和修改后重新发布。完整条款见 [EULA.md](EULA.md)。

### macOS 提示无法验证开发者怎么办？

请以当前 Release 页面中的签名状态和安装说明为准。未完成公证的版本可能需要手动允许首次启动。

## 当前版本与未来方向

`0.1.3` 重点是长篇连续性（章节总结、时间与退场）、创作 Agent（写手 / 小精灵 / 创世）与模型网关兼容性。

未来会继续改善角色卡兼容性、长篇故事记忆和创作工具，并在另行授权的前提下探索商业授权、官方服务和团队场景。

## 许可

Loresis 为专有软件，仅授予个人、非商业使用许可。

完整条款见 [EULA.md](EULA.md)。第三方组件声明见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
