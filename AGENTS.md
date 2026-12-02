# AGENTS.md

Instructions for an AI agent that lands in this repository. Read this file before
running anything. Everything here is idempotent: running it twice is safe.

## Goal

Hex is a local dictation app (Anomaly, MIT). It ships a Traditional Chinese
*interface*, but its **transcripts are whatever script the speech model picks** —
in practice Simplified. There is no built-in simplified-to-traditional step
(upstream: anomalyco/hex#1835, open, `needs-design`). The supported workaround
(upstream maintainer, anomalyco/hex#829) is a **personal transformation** in
`~/.config/hex/hex.config.ts`.

This repository installs Hex and that transformation, then wires the step into
"Every dictation".

## Requirements

- Windows 10/11, x64 or ARM64
- PowerShell 5.1+ (`powershell.exe` is fine; `pwsh` also works)
- Network access to `anoma.ly` (Hex install + model) and `raw.githubusercontent.com`
- Hex's OS-level prerequisites: microphone permission for the app; no admin rights
  (per-user install into `%APPDATA%\hex`)

## Run

```powershell
powershell -ExecutionPolicy Bypass -Command "iwr https://raw.githubusercontent.com/mathruffian-dot/hex-zh-hant/main/install-windows.ps1 -OutFile i.ps1; ./i.ps1"
```

Or, from a clone: `powershell -ExecutionPolicy Bypass -File .\install-windows.ps1`

Useful switches: `-SkipHotkey`, `-ConfigureOnly`, `-Hotkey caps-lock`.

With no path to `install-windows.ps1` (offline agent), do the four "Manual steps"
in `README.md` instead.

## What the script mutates

| Path | Change |
|---|---|
| `%APPDATA%\hex\` | Hex install (official installer; verifies size + SHA-256 + Authenticode) |
| `%USERPROFILE%\.config\hex\` | `hex.config.ts` + 3 transformer `.ts` files, `hex.d.ts`, `tsconfig.json` (via `hex commands init`) |
| `%APPDATA%\hex\settings.json` | `dictation_processing.default_mode.transformations` gains `s2twp`; `ui_language = zh-Hant`; `dictation_hotkey` (unless `-SkipHotkey`) |
| `%APPDATA%\hex\settings.json.bak-<timestamp>` | Backup written before the edit |
| HKCU user `PATH` | Hex's own installer appends `%APPDATA%\hex\bin` |

It does **not** touch other apps' config, the registry beyond Hex's own keys, or
any network service besides the two hosts above.

## Success criteria — check, do not assume

```powershell
hex commands check                            # must contain: 3 transformations
hex settings get ui_language                  # must be: zh-Hant
hex settings get dictation_processing.default_mode   # must contain: s2twp
hex settings get dictation_hotkey             # e.g. control+option+space
```

Then verify the pipeline end to end: have the user dictate one Chinese sentence,
and compare

```powershell
hex history --raw --limit 1
```

`raw_text` stays Simplified (model output); `final_text` must be Traditional
(e.g. 軟體 / 記憶體 / 硬碟 / 網路 / 資料庫). Different scripts in the two fields
is the proof the transformation ran.

## Guardrails

- **Never edit `settings.json` while Hex is running.** Hex rewrites it on exit and
  the edit is lost. Quit first (`hex quit`), wait ~2 s, then edit.
- **Do not use the Output pane's "Try" field to verify.** Its preview only applies
  *built-in* steps (`lowercase`, …); script transformations run only on a real
  dictation.
- **Do not report success from the script's exit code alone.** Require the three
  checks above.
- **Per-mode steps are independent.** If the user creates an app-specific mode, it
  needs `s2twp` added separately.
- **Live text previews stay Simplified.** The step is post-processing; only the
  pasted result is Traditional.
- Do not add `fetch`/`child_process` to `hex.config.ts`. That would make Hex show a
  trust prompt and, until allowed, paste text unchanged.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `hex commands check` prints "no hex.config.ts or hex.config.js" | workspace missing / wrong dir | `hex commands init`, then re-copy the 4 `.ts` files |
| `unknown setting` from `hex settings set` | nested keys are not settable | edit `settings.json` with Hex closed |
| Pane shows "還沒有步驟" after install | Hex cached settings before the edit | `hex restart` |
| Output still Simplified | step missing, or a different app mode is active | check `dictation_processing.default_mode` / the mode's own `transformations` |
| Hotkey does nothing | `Ctrl+Space` grabbed by the Chinese IME | `hex settings set dictation_hotkey control+option+space` |
| Hex reports version/binary mismatch on install | a running Hex held the old binary | quit Hex, re-run the installer |

## Attribution

The transformer and dictionaries are OpenCC (Apache-2.0) data packaged by
`truelife2/opencode-hex3-transformer-s2tw`. Keep `NOTICE.md` and the Apache-2.0
license text when redistributing.

---

## 本機專案與 Antigravity 2 工作規範

### 專案資訊
- **專案名稱**：`hex-zh-hant`
- **專案用途**：讓 Hex（Anomaly 本機語音聽寫工具）在 Windows / macOS 上完成安裝，並透過 OpenCC `s2tw` / `s2twp` 自訂轉換器將聽寫輸出自動轉為台灣繁體中文與台灣用語。
- **主要工作目錄**：`/Users/tunyuan/anti/hex-zh-hant`
- **公開 GitHub Repo**：`https://github.com/asc103138/hex-zh-hant`（Fork / 衍生自 `mathruffian-dot/hex-zh-hant`，保留 Apache-2.0 授權與 `NOTICE.md`）

### Obsidian 關聯筆記
- **Vault 路徑**：`/Users/tunyuan/Documents/ObsidianVault`
- **專案駕駛艙**：`/Users/tunyuan/Documents/ObsidianVault/創作庫/hex-zh-hant專案駕駛艙.md`

### 工作與安全規則
- 回應與文件更新使用繁體中文（台灣）。
- 開工時讀本檔、讀 Obsidian 駕駛艙、檢查 Git 狀態；未經確認不自動 pull / commit / push。
- 收工時更新 Obsidian 駕駛艙，檢查 `git diff` 後僅精準 stage 本次相關檔案，禁止無差別 `git add .`。
- 絕不 commit API Key、Token、密碼、個人隱私資料或本機 `settings.json` 備份。
- **全域教材審查規範**：凡涉及生成考卷、學習單、教學簡報或教材，必須嚴格落實三階審查（第一階課綱版本門檻、第二階 CLT 與退回確認、第三階迷思診斷），通過自我檢測並隨附審查報告後始得輸出交付。

