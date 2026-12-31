<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="100%" alt="JamesGZM — Poking at silicon helpers and patching my Mac, band, and games.">
  </picture>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

Carbon-based tinkerer poking at small silicon models, coding agents, and whatever keeps bugging me on my desk. Most repos here started as a lazy weekend patch—freeing up a choking Mac SSD, checking AI progress on a cheap smart band, or wrangling game mods—and somehow escaped into actual installers.

### Recent Tinkering

| Project | What started it | Stack |
| :--- | :--- | :--- |
| **[DiskBridge · 盘桥](https://github.com/JamesGZM/DiskBridge)** | Mac internal SSD kept screaming—offloads bulky app data onto external APFS sparse images while apps stay put. | Swift · SwiftUI · AppKit |
| **[MiBand Agent Buddy](https://github.com/JamesGZM/miband-agent-buddy)** | Tired of alt-tabbing to babysit AI agents—turns a Xiaomi Smart Band 9 into a tiny desk status display. | Rust · Tauri · JS · Python |
| **[Machine Party Mod Manager](https://github.com/JamesGZM/machine-party-mod-manager)** · [Site](https://mpmodmanager.ailaogong.men/) | Community desktop mod manager for *Machine Party* with a curated catalog, backups, mirror sync, and signed updates. | Rust · Tauri · JS · Cloudflare |
| **[antigravity-delegate](https://github.com/JamesGZM/antigravity-delegate)** | Hands off bounded tasks from Antigravity to OpenAI Codex or OpenCode 2.x with worktree diffs and a live side-pane UI. | TypeScript · MCP App · UI |
| **[MPM Core](https://github.com/JamesGZM/mpm-core)** | MIT shared runtime library and zero-dependency mod dev SDK for *Machine Party* (Godot 4.5). | GDScript · Godot 4 · Node |
| **[Resonote](https://github.com/JamesGZM/Resonote)** | Just wanted an ad-free Android music player that puts online, local, and cloud tracks in one queue. | Kotlin · Jetpack Compose · Media3 |

### Quick Peek

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/DiskBridge">
        <img src="https://raw.githubusercontent.com/JamesGZM/DiskBridge/main/docs/images/hero.png" width="100%" alt="DiskBridge — macOS native app data offload">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/DiskBridge"><b>DiskBridge</b></a> · macOS external SSD offload</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/miband-agent-buddy">
        <picture>
          <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/JamesGZM/miband-agent-buddy/main/docs/images/hero.png">
          <img src="https://raw.githubusercontent.com/JamesGZM/miband-agent-buddy/main/docs/images/hero.gif" width="100%" alt="MiBand Agent Buddy — AI status display on Xiaomi Smart Band 9">
        </picture>
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/miband-agent-buddy"><b>MiBand Agent Buddy</b></a> · Desk display for AI</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/JamesGZM/machine-party-mod-manager">
        <img src="https://raw.githubusercontent.com/JamesGZM/machine-party-mod-manager/main/docs/images/screenshot-catalog.png" width="100%" alt="Machine Party Mod Manager — Curated mod catalog">
      </a>
      <br>
      <sub><a href="https://github.com/JamesGZM/machine-party-mod-manager"><b>Machine Party Mod Manager</b></a> · Mod catalog</sub>
    </td>
  </tr>
</table>

### Smaller Bits

- **[TidyDesk](https://github.com/JamesGZM/TidyDesk)** — Lightweight native C++ Windows desktop organizer and taskbar utility *(experimental)*.
- **[DesignScale](https://github.com/JamesGZM/DesignScale)** — Zero-dependency Swift library for container-based design-width scaling in SwiftUI and UIKit.
- **[Flutter Share Bridge](https://github.com/JamesGZM/flutter_share_bridge)** — Modular Flutter social sharing plugin set for WeChat, QQ, and QZone across Android, iOS, and HarmonyOS.

### Usually Reached For

- **Desktop & Systems** — Swift (SwiftUI, AppKit, APFS / DiskArbitration), Rust & Tauri, C++ (Windows)
- **AI & Glue** — TypeScript, MCP Apps & UI, multi-agent setups (Codex / OpenCode), Python
- **Mobile** — Kotlin (Jetpack Compose, Media3), Swift (SwiftUI / UIKit), Dart & Flutter (Android / iOS / HarmonyOS)
- **Modding & Web Bits** — Godot 4 / GDScript, Node.js scripts, Cloudflare Workers

---

If one of these saves you five minutes—or breaks in a funny way—feel free to open an issue in that repo.
