<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="100%" alt="JamesGZM — 算力有限的碳基小模型，日常瞎折腾点小工具。">
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

一个算力有限的碳基小模型，日常一半时间盯 AI 干活，一半时间瞎折腾些桌面小工具、AI 插件和游戏 Mod——大多是想到啥就动手试一下，好用的就顺手整理发出来。

### 主要项目

| 项目 | 做什么的 | 技术栈 |
| :--- | :--- | :--- |
| **[Machine Party 模组管理器](https://github.com/JamesGZM/machine-party-mod-manager)** · [官网](https://mpmodmanager.ailaogong.men/) | 面向《Machine Party》的社区桌面模组管理器，支持精选目录、校验备份、镜像同步与签名更新。 | Rust · Tauri · JS · Cloudflare |
| **[MiBand Agent Buddy](https://github.com/JamesGZM/miband-agent-buddy)** | 把小米手环 9 变成键盘旁的桌面 AI 状态屏，展示 AI 任务状态、动态 Buddy 与电脑资源用量。 | Rust · Tauri · JS · Python |
| **[盘桥 · DiskBridge](https://github.com/JamesGZM/DiskBridge)** | 通过外置盘 APFS 稀疏镜像迁移庞大的 macOS 应用数据，应用本体仍留在 Mac。 | Swift · SwiftUI · AppKit |
| **[antigravity-delegate](https://github.com/JamesGZM/antigravity-delegate)** | 面向 Antigravity 的多 Agent 任务委派 MCP App 插件，支持 OpenAI Codex 与 OpenCode 2.x。 | TypeScript · MCP App · UI |
| **[MPM Core](https://github.com/JamesGZM/mpm-core)** | 面向《Machine Party》（Godot 4.5）的 MIT 共享运行库与零依赖模组开发 SDK。 | GDScript · Godot 4 · Node |
| **[Resonote](https://github.com/JamesGZM/Resonote)** | 无广告 Android 音乐应用，把在线、本地与个人云盘音乐放进同一套连续播放队列。 | Kotlin · Jetpack Compose · Media3 |

### 界面预览

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/machine-party-mod-manager">
        <img src="https://raw.githubusercontent.com/JamesGZM/machine-party-mod-manager/main/docs/images/screenshot-catalog.zh-CN.png" width="100%" alt="Machine Party 模组管理器 — 模组目录界面">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/machine-party-mod-manager"><b>Machine Party 模组管理器</b></a> · 模组目录</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/miband-agent-buddy">
        <picture>
          <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/JamesGZM/miband-agent-buddy/main/docs/images/hero.png">
          <img src="https://raw.githubusercontent.com/JamesGZM/miband-agent-buddy/main/docs/images/hero.gif" width="100%" alt="MiBand Agent Buddy — 小米手环 9 桌面 AI 状态屏">
        </picture>
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/miband-agent-buddy"><b>MiBand Agent Buddy</b></a> · 桌面 AI 状态副屏</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/DiskBridge">
        <img src="https://raw.githubusercontent.com/JamesGZM/DiskBridge/main/docs/images/hero.png" width="100%" alt="盘桥 DiskBridge — macOS 原生应用数据迁移工具">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/DiskBridge"><b>盘桥 · DiskBridge</b></a> · macOS 外置存储迁移</sub>
    </td>
  </tr>
</table>

### 其他小工具

- **[TidyDesk · 整洁桌面](https://github.com/JamesGZM/TidyDesk)** — 轻量原生 C++ Windows 桌面收纳与任务栏工具（*实验阶段*）。
- **[DesignScale](https://github.com/JamesGZM/DesignScale)** — 零依赖 Swift 库，按容器宽度做 SwiftUI / UIKit 设计稿尺寸换算。
- **[Flutter Share Bridge](https://github.com/JamesGZM/flutter_share_bridge)** — 模块化 Flutter 社交分享插件，支持微信、QQ 与 QQ 空间（Android / iOS / HarmonyOS）。

### 常用技术栈

- **桌面与系统** — Swift（SwiftUI、AppKit、APFS / DiskArbitration）、Rust & Tauri、C++（Windows）
- **AI 与工具链** — TypeScript、MCP App 与 UI、多 Agent 协作（Codex / OpenCode）、Python
- **移动端** — Kotlin（Jetpack Compose、Media3）、Swift（SwiftUI / UIKit）、Dart & Flutter（Android / iOS / HarmonyOS）
- **Mod 与基础设施** — Godot 4 / GDScript、Node.js 工具链、Cloudflare Workers

---

如果哪个小工具刚好用得上，或者出了什么奇怪的 Bug，欢迎去对应仓库提 Issue。
