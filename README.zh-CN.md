<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="100%" alt="JamesGZM — 一边探索硅基小模型，一边给电脑、手环和游戏打补丁。">
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

一个普通的碳基折腾党，日常沉迷探索硅基小模型，顺便给自己的电脑、手环和常玩的游戏打打补丁。下面的仓库大多起源于某个忍不了的小瞬间——比如 Mac 硬盘又红了、切窗口看 AI 进度太烦、或者装个 Mod 太折腾——写着写着不小心就打包成了正经软件。

### 最近折腾出来的

| 项目 | 当初怎么开始的 | 用到的技术 |
| :--- | :--- | :--- |
| **[盘桥 · DiskBridge](https://github.com/JamesGZM/DiskBridge)** | 受不了 Mac 内置硬盘天天告急——通过外置盘 APFS 稀疏镜像迁移庞大应用数据，应用本体留在原地。 | Swift · SwiftUI · AppKit |
| **[MiBand Agent Buddy](https://github.com/JamesGZM/miband-agent-buddy)** | 懒得老切窗口盯 AI 打工——把小米手环 9 放键盘旁边，看 AI 任务状态、动态 Buddy 和电脑资源用量。 | Rust · Tauri · JS · Python |
| **[Machine Party 模组管理器](https://github.com/JamesGZM/machine-party-mod-manager)** · [官网](https://mpmodmanager.ailaogong.men/) | 面向《Machine Party》的社区桌面模组管理器，带精选目录、校验备份、镜像同步和签名更新。 | Rust · Tauri · JS · Cloudflare |
| **[antigravity-delegate](https://github.com/JamesGZM/antigravity-delegate)** | 在 Antigravity 里把独立子任务丢给 OpenAI Codex 或 OpenCode 2.x 跑，带 worktree 隔离、Diff 和侧边栏 UI。 | TypeScript · MCP App · UI |
| **[MPM Core](https://github.com/JamesGZM/mpm-core)** | 面向《Machine Party》（Godot 4.5）的 MIT 共享运行库与零依赖模组开发 SDK。 | GDScript · Godot 4 · Node |
| **[Resonote](https://github.com/JamesGZM/Resonote)** | 单纯想要个没广告的 Android 音乐 App，把在线、本地和个人云盘放进同一条播放队列。 | Kotlin · Jetpack Compose · Media3 |

### 顺手截的图

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/DiskBridge">
        <img src="https://raw.githubusercontent.com/JamesGZM/DiskBridge/main/docs/images/hero.png" width="100%" alt="盘桥 DiskBridge — macOS 原生应用数据迁移工具">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/DiskBridge"><b>盘桥 · DiskBridge</b></a> · macOS 外置存储迁移</sub>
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
      <a href="https://github.com/JamesGZM/machine-party-mod-manager">
        <img src="https://raw.githubusercontent.com/JamesGZM/machine-party-mod-manager/main/docs/images/screenshot-catalog.zh-CN.png" width="100%" alt="Machine Party 模组管理器 — 模组目录界面">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/machine-party-mod-manager"><b>Machine Party 模组管理器</b></a> · 模组目录</sub>
    </td>
  </tr>
</table>

### 顺手写过的小东西

- **[TidyDesk · 整洁桌面](https://github.com/JamesGZM/TidyDesk)** — 轻量原生 C++ Windows 桌面收纳与任务栏工具（*实验阶段*）。
- **[DesignScale](https://github.com/JamesGZM/DesignScale)** — 零依赖 Swift 库，按容器宽度做 SwiftUI / UIKit 设计稿尺寸换算。
- **[Flutter Share Bridge](https://github.com/JamesGZM/flutter_share_bridge)** — 模块化 Flutter 社交分享插件，支持微信、QQ 与 QQ 空间（Android / iOS / HarmonyOS）。

### 平时顺手的工具

- **桌面与系统** — Swift（SwiftUI、AppKit、APFS / DiskArbitration）、Rust & Tauri、C++（Windows）
- **AI 与胶水** — TypeScript、MCP App 与 UI、多 Agent 协作（Codex / OpenCode）、Python
- **移动端** — Kotlin（Jetpack Compose、Media3）、Swift（SwiftUI / UIKit）、Dart & Flutter（Android / iOS / HarmonyOS）
- **Mod 与周边** — Godot 4 / GDScript、Node.js 脚本、Cloudflare Workers

---

如果哪个小工具刚好帮你省了五分钟，或者出了什么离谱的 Bug，欢迎直接去对应仓库提 Issue。
