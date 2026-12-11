# Hi, I'm Mark Levente Varga 👋

**Senior Software Engineer** · **Creator of [Mango Editor](https://github.com/MarkVarga/mango-editor)** · React · TypeScript · Go · Node.js · C#/.NET  
📍 Budapest, Hungary · EU & Brazil Work Authorization  
🌐 [markvarga.github.io](https://markvarga.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/markleventevarga/) · ✉️ [vargamarklevente@gmail.com](mailto:vargamarklevente@gmail.com)

---

## 🥭 Featured Project — [Mango Editor (`mg`)](https://github.com/MarkVarga/mango-editor) · [Website](https://markvarga.github.io/mango-editor/)

> **A fast, zero-modal terminal IDE for code, Git, and AI coding agents — written in pure Go (`CGO_ENABLED=0`), instant startup, single static binary.**

<p align="center">
  <a href="https://github.com/MarkVarga/mango-editor">
    <img src="https://raw.githubusercontent.com/MarkVarga/mango-editor/main/docs/assets/demo-v0.10.0.gif" alt="Mango Editor v0.10.0 — WYSIWYG Which-Key Sub-Menus, Inline Git Hunk Diff, Filterable Open Tabs, Markdown Preview, Formatter &amp; LSP Pickers, and Unsaved Changes Confirmation" width="880" />
  </a>
</p>

- **3-tab zero-clutter workspace (`Alt+1/2/3`)**: **Editor** (split panes, Markdown Preview `Ctrl+K v m`, inline Git hunk diff & atomic revert `Ctrl+K v h`, Smart Select `Ctrl+K l S`, Jump Mode `Ctrl+K j`, filterable open tabs `Ctrl+K Tab`, viewport-scoped highlighting for 25k+ line files, multi-server LSP + Mason LSP/Formatter pickers `Ctrl+K l c` / `Ctrl+K l f`, hover/error highlight & copy, project switcher `Ctrl+K P`), **Git** (Magit-inspired inline diffs, file/hunk/line staging, commits, branches, gutter diff signs), and **Agents & Terminals**.
- **Embedded PTY/VT Agents (`Alt+3`)**: pure-Go cross-platform terminals (`xpty` + `vt`) with auto-detected presets (Claude Code, Codex, OpenCode, Antigravity, Aider, Shell), live waiting-for-input alerts (`3 Agents (N · K!)`), `Ctrl+K` Which-Key inside running terminals, and a `Ctrl+K Tab` session switcher.
- **ARKAW Mode (*Agents Running Keep AWake*)**: native OS sleep/screen prevention (`SetThreadExecutionState`, `caffeinate`, `systemd-inhibit`, `termux-wake-lock`) while agents are running, with 15s grace auto-release (`Ctrl+K v w`).
- **Zero-modal ergonomics & full mouse support**: familiar shortcuts (`Ctrl+S/Z/Y/C/X/V`), 100% WYSIWYG `Ctrl+K` Which-Key sub-menus (`+LSP & Tools` / `+View & Splits`), unsaved-changes confirmation popup, sticky visual column, and click/drag/scroll across all 3 workspaces.
- **Cross-platform static binary**: Linux, macOS, Windows, and Android/Termux — `go install github.com/MarkVarga/mango-editor/cmd/mg@latest` or [Download `v0.10.0`](https://github.com/MarkVarga/mango-editor/releases/tag/v0.10.0).

---

## What I Build
- **Frontend & UI Architecture**: React 19, TypeScript, TanStack Query, MobX, Redux, Zod, Vite, Tailwind CSS.
- **Systems & Backend**: Go (Bubble Tea v2, LSP JSON-RPC, CLI tools), Node.js / Express, C# / .NET.
- **Quality & Test Automation**: Playwright, Vitest, Jest, Cypress, CI/CD quality gates (Azure DevOps & GitHub Actions).
- **AI-Native Engineering**: Custom Claude Code multi-agent harnesses, lifecycle hooks, skills, MCP servers, and local Ollama RAG prototypes.
