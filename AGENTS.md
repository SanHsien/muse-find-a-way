# AGENTS.md — muse-find-a-way

本倉庫為 [`kevintsai1202/muse-find-a-way`](https://github.com/kevintsai1202/muse-find-a-way) 之維護 fork（`SanHsien/muse-find-a-way`，MIT 授權）：被網站阻擋時的換路、只走正門與交付對帳技能（台灣網站路由清單與第三方工具 6 項安檢）。

## 規則

- 專案指令檔僅維護本檔，不新增 `CLAUDE.md` 或 `GEMINI.md`。
- 所有推送與 PR 僅指向 `SanHsien/muse-find-a-way`（`upstream` remote 已設 `no_push`）。
- 修改任何上游持有檔案時，必須同步更新 5 欄式 `docs/DIVERGENCE.md` 並通過 `python tools/check_divergence.py`。
- 不執行上游未審查之安裝指令，不將第三方技能自動寫入全域 agent 設定。

## 驗證指令

```powershell
pwsh -NoProfile -File tools/dev_check.ps1
python -m ruff check tools tests_fork
python tools/check_upstream_updates.py --strict
```
