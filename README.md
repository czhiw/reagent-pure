# ReAgent 安装包 · 无模型服务 / 隧道 变体（reagent-pure）

内部代号「纯净版」：把 ReAgent 主程序 + 全部运行环境打成**一个 Windows 安装包**，
**不含**内置模型服务 / 算力（codebuddy、py311）与公网隧道（frpc、tunnel.mjs、update-agent.mjs）。
**对外与完整版同一身份**（安装向导名称、注册表 `HKCU\Software\Reagent`、安装目录 `%LOCALAPPDATA%\Programs\Reagent`、卸载项都一样，界面里不出现「纯净版」字样），仅载荷不同；两侧**不能并存**安装。

| 项 | 完整版（reagent-project） | 纯净版（本仓库） |
|---|---|---|
| 安装包 | `Reagent-Setup-<ver>-x64.exe` | `Reagent-Setup-<ver>-x64.exe`（同一产品名，版本同线） |
| 主程序 `app/` | ✅ | ✅ |
| 运行环境 Node 24 / JRE 21 / Git / Python(embed) / pi | ✅ | ✅ |
| 桌面客户端（Electron 外壳） | ✅ | ✅ |
| 内置技能（skill-creator / handwritten-table-ocr） | ✅ | ✅ |
| 每日签到工具 | ✅ | ✅ |
| 内置模型服务 codebuddy + py311 | ✅ | ❌ |
| 公网隧道 frpc / tunnel.mjs / update-agent.mjs | ✅ | ❌ |
| 注册表 / 安装目录 | `HKCU\Software\Reagent` → `%LOCALAPPDATA%\Programs\Reagent` | 相同（不能与完整版并存） |
| 默认 HTTP 端口 | 8787 | 8787 |

安装后**没有预置任何模型**：引导页只有「软件授权 → 管理员账号 → 进入工作台」两步（`patch-app.mjs --no-model-service`），进工作台后在「模型管理」里自行添加（API Key 由用户自备）。`build\pure-bin\` 里没有 onboard / model-platform 脚本。

## 目录结构

```
build/
  build-pure-installer.ps1    一键重建脚本（stage → 补丁 → makensis）
  installer/reagent-pure.nsi  NSIS 安装脚本（对外身份同完整版：Reagent 智能体工作台）
  pure-bin/                   安装到 <安装目录>\bin 的脚本集（不含 frpc/tunnel/update-agent）
    onboard.mjs / model-platform.mjs / server-start.cmd / ... 
release/
  v1.0.002/                   本版本（主程序 1.0.002）安装包管理目录（exe 不入库，走 GitHub Releases）
docs/
  版本说明-v0.1.0.md
  版本列表与功能更新总览.md
```

## 构建

```powershell
# 需要完整版仓库（D:\code\48reagent-for-window）提供工具链缓存与主程序 zip；
# 或用 -ToolchainDir 指到任意含 tools\nsis-src\...\makensis.exe 的 build 目录
powershell -ExecutionPolicy Bypass -File build\build-pure-installer.ps1 -Version 0.1.0
```

工具链目录（`-ToolchainDir`，默认 `..\48reagent-for-window\build`）提供：
`tools/`（node / jre / git / electron / nsis / 图标 / patch-app.mjs）、`payload/`（证书、README、ssl）、
`vendor/`（内置技能 + 签到工具）、`client/`（Electron 外壳 main.mjs / splash.html）；
主程序 zip 与 `reagent-skill/skills.zip` 从仓库根读取。

## 版本与发布

- 版本号：与完整版同线（当前 `0.12.0`，对应主程序 `1.0.002`）
- 产物：`release\v<主程序版本>\Reagent-Pure-Setup-<版本>-x64.exe`，同时挂 GitHub Releases（tag `v<版本>`）
- 安装包 exe 不入库（`.gitignore` 排除）
