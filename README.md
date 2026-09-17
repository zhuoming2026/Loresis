<div align="center">

<img src="assets/icon.png" width="88" alt="Loresis 图标">

# Loresis

### 你准备好开启一场新的冒险了吗？

你可以导入喜欢的角色卡，或从一个想法开始创建世界，这一切都有 AI 辅助你完成。

[![当前版本](https://img.shields.io/github/v/tag/zhuoming2026/Loresis?style=for-the-badge&label=%E5%BD%93%E5%89%8D%E7%89%88%E6%9C%AC&color=E8A598&labelColor=3D3130)](https://github.com/zhuoming2026/Loresis/releases)
[![免费](https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-Mac%20%C2%B7%20Windows%20%C2%B7%20Docker-E8A598?style=for-the-badge&labelColor=3D3130)](https://zhuoming2026.github.io/Loresis/#more-install)
[![SillyTavern](https://img.shields.io/badge/SillyTavern-%E8%A7%92%E8%89%B2%E5%8D%A1%E5%85%BC%E5%AE%B9-E8A598?style=for-the-badge&labelColor=3D3130)](https://zhuoming2026.github.io/Loresis/#ch2)

[⬇️ 下载最新版本](https://github.com/zhuoming2026/Loresis/releases/latest) · [📖 新手手册](https://zhuoming2026.github.io/Loresis/) · [隐私说明](PRIVACY.md) · [支持与反馈](SUPPORT.md) · [更新日志](CHANGELOG.md)

</div>

---

<div align="center">

## 📖 第一次来？先翻翻新手手册

<a href="https://zhuoming2026.github.io/Loresis/">
  <img src="assets/hero.png" width="880" alt="Loresis 新手手册主视觉 —— 点击打开图文教程">
</a>

**👆 点击上图，直接打开图文新手手册**

从配置模型、导入角色卡，到创世开局和第一轮写作，跟着截图一步步走，几分钟就能跑起你的第一场冒险。

<sub>新手导览：
<a href="https://zhuoming2026.github.io/Loresis/#ch1">① 配置模型和主角</a> ·
<a href="https://zhuoming2026.github.io/Loresis/#ch2">② 导入角色卡</a> ·
<a href="https://zhuoming2026.github.io/Loresis/#ch3">③ 开始会话</a> ·
<a href="https://zhuoming2026.github.io/Loresis/#ch4">④ 定制写手</a> ·
<a href="https://zhuoming2026.github.io/Loresis/#ch5">⑤ 创建自己的世界</a> ·
<a href="https://zhuoming2026.github.io/Loresis/#ch6">⑥ 主题和设置</a>
</sub>

</div>

---

<div align="center">

## ✨ 三件事，Loresis 都能帮你做到

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="https://zhuoming2026.github.io/Loresis/#features">
        <img src="assets/feature-adventure.png" width="250" alt="冒险">
      </a>
      <h3>🐾 冒险</h3>
      <sub>导入你喜欢的酒馆角色卡——MVU 变量、状态栏等生态能力开箱即用。自带记忆系统，还有 AI 陪你聊剧情，一起冒险。</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://zhuoming2026.github.io/Loresis/#features">
        <img src="assets/feature-writer.png" width="250" alt="写手">
      </a>
      <h3>✍️ 写手</h3>
      <sub>自定义写作风格、字数、思维链；支持直接导入酒馆预设获得提示词片段，还有 AI 帮你打造不同风格的写手。</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://zhuoming2026.github.io/Loresis/#features">
        <img src="assets/feature-world.png" width="250" alt="创世">
      </a>
      <h3>🌍 创世</h3>
      <sub>从一个想法开始，搭建属于你的世界。这一步并不难，有 AI 帮助你完善世界观和角色设定。穿越修仙还是异能觉醒，都可以在 Loresis 中实现。</sub>
    </td>
  </tr>
</table>

</div>

---

## 🚀 快速开始

第一次使用建议直接阅读 [📖 新手手册](https://zhuoming2026.github.io/Loresis/)，教程会带你完成模型配置、角色卡导入、创世、故事解析、开局和第一轮写作。

Loresis 支持两条主路径：

```text
导入角色卡 → 故事解析 → 选择开场/主角/写手 → 开始故事

创建世界 → 保存为故事 → 故事解析 → 选择开场/主角/写手 → 开始故事
```

桌面版前往 [Releases](https://github.com/zhuoming2026/Loresis/releases/latest) 下载安装包（当前版本 `0.1.4`）。macOS 若提示无法验证开发者，请以 Release 页面中的签名状态和安装说明为准。

## 🐳 Docker 部署（可选）

适合 NAS、Linux 服务器或不想安装桌面版的场景。通过浏览器访问，数据保存在本地卷中。

**前置要求**：已安装 Docker（含 compose 插件）。

**快速开始**（一行命令，数据保存在 `~/loresis-data/`）：

```bash
docker run -d --name loresis -p 3000:3000 -v ~/loresis-data:/data \
  ghcr.io/zhuoming2026/loresis:latest
```

然后打开 http://localhost:3000 ，首次进入设置页填写模型配置即可使用。

**安装为 PWA**：Docker 版内置 PWA。使用 `http://localhost:3000` 访问时，支持的浏览器会提供“安装应用”入口；通过局域网 IP 访问时，需要先用 HTTPS 反向代理，否则浏览器通常不会允许安装。PWA 离线只缓存前端界面，故事数据、设置和 AI 生成仍需要 Docker 服务运行。

**使用 compose**（便于升级与管理，无需准备任何文件）：

```bash
mkdir loresis && cd loresis
# 下载 [compose.yaml](compose.yaml)（右键另存到当前目录）
docker compose up -d
```

启动后打开 http://localhost:3000 ，首次进入设置页填写模型配置即可使用（配置自动保存到数据卷，重启不丢）。需要自定义模型服务商时，可参考 [.env.example](.env.example) 用环境变量覆盖。

**升级**：`docker compose pull && docker compose up -d`（或 `docker pull` + `docker rm -f` + 重新 `docker run`）。数据在卷中，升级不丢。

**数据备份**：备份数据目录（如 `~/loresis-data/`）即可，角色卡、故事、会话与模型配置都在其中。

> ⚠️ 安全提示：Loresis 没有内置登录鉴权。请仅在受信任的局域网中使用，不要直接把端口暴露到公网；如需远程访问，建议通过反向代理（如 Caddy、nginx）加 basic auth，或使用 Tailscale 等私有网络。

## 📦 支持的内容

- PNG、WebP、JPEG、JSON 角色卡；
- Markdown 世界书；
- SillyTavern 写手预设；
- 自定义主角模板、写手和快速提示词。


## 🔒 数据与隐私

角色卡、故事、会话和设置保存在本地。只有你配置的模型请求会发送到对应的模型服务商。

Loresis 不提供托管式故事账号，也不会自动上传你的本地故事数据。请定期备份 Loresis 的用户数据目录。

完整说明见 [隐私说明](PRIVACY.md)。

## ❓ 常见问题

<details>
<summary><b>我需要什么模型？</b></summary>
<br>

你需要配置一个兼容 OpenAI API 格式的模型服务。模型选择取决于你的写作需求和服务商。

</details>

<details>
<summary><b>可以离线使用吗？</b></summary>
<br>

本地界面和本地数据可以使用，但 AI 生成需要网络和可用的模型服务。

</details>

<details>
<summary><b>支持我的 SillyTavern 角色卡吗？</b></summary>
<br>

Loresis 会尽量兼容常见角色卡格式。复杂的 MVU、脚本、HTML 或自定义扩展可能需要单独验证。

</details>

<details>
<summary><b>Loresis 是开源软件吗？</b></summary>
<br>

不是。Loresis 是闭源专有软件，公开仓库只提供发行说明、教程入口和二进制安装包。

</details>

<details>
<summary><b>可以商业使用吗？</b></summary>
<br>

当前版本仅允许个人、非商业使用。禁止销售、出租、转售、商业集成、SaaS/API 化和修改后重新发布。完整条款见 [EULA.md](EULA.md)。

</details>

<details>
<summary><b>macOS 提示无法验证开发者怎么办？</b></summary>
<br>

请以当前 Release 页面中的签名状态和安装说明为准。未完成公证的版本可能需要手动允许首次启动。

</details>

更多问题请查看 [新手手册的 FAQ 章节](https://zhuoming2026.github.io/Loresis/#more-debug) 或 [支持与反馈](SUPPORT.md)。

## 🗺️ 当前版本与未来方向

`0.1.4` 重点是更完整的酒馆角色卡与状态栏支持、可持续修改的故事定义，以及长篇故事的历史整理。

未来会继续改善角色卡兼容性、长篇故事记忆和创作工具，并在另行授权的前提下探索商业授权、官方服务和团队场景。

详细更新内容见 [CHANGELOG.md](CHANGELOG.md)。

## 📄 许可

Loresis 为专有软件，仅授予个人、非商业使用许可。

完整条款见 [EULA.md](EULA.md)。第三方组件声明见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。

---

<div align="center">

<img src="assets/logo1.png" width="110" alt="logo">

<sub>Loresis · 所有数据保存在本地 · 你的下一段冒险，从这里开始 🐾</sub>

</div>
