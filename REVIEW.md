# REVIEW.md

## 2026-12-30 初次 Fork 安全掃描、架構補齊與深度覆核

- **基準版本**：`kevintsai1202/muse-find-a-way` `main` `1cd80f6f1790eb74ad7983b1a5e10422246b69e9`（PR `#0`、Issue `#0`［upstream issues 功能已停用］）
- **授權**：`MIT`（見 [`LICENSE`](LICENSE)）。
- **靜態安檢**：執行 `verify_agent_skill_pack_safety.py --pack .`（掃描 `22` 檔、未掃描 `0` 個）：
  - `[PASS]` `EXIT=0`、`FAIL 0` 項、`REVIEW 2` 項：
    - `.git/hooks/pre-receive.sample`（第 14 行）— Git 預設範例 hook（未啟用）。
    - `skills/find-a-way/vetting.md`（第 10 行）— 明確為安全警示文字（提醒檢查 `curl ... | bash`），非執行指示。
  - 人工逐行審閱 `AGENTS-addon.md`、`skills/find-a-way/SKILL.md`、`routes.md`、`vetting.md`：明訂「只走正門、不繞付費牆、不替使用者登入、不讀 Cookie、付費轉載與封存亦不讀、交付前逐項對帳」，安全邊界清晰無誤。

### 已發現並修復項目

- **[Low] 維護層與契約測試補齊（`tools/`、`tests_fork/`、`.github/`、`README.md`、`README.en.md`）**
  - 於上游繁中 `README.md` 與英文 `README.en.md` 頂部補上 fork 來源與維護文件入口，保留上游全文並登記 `docs/DIVERGENCE.md`。
  - 新增 `tests_fork/test_fork_tools.py` 驗證 `skills/find-a-way/{SKILL,routes,vetting}.md` 與 `AGENTS-addon.md` 完整性、YAML frontmatter 閉合及連結無斷鏈。
  - `tools/upstream_baseline.json` 使用完整 GitHub `.git` URL，並接通 Windows CI、CodeQL、Dependabot 與每週 upstream check。
  - 狀態：**Fixed in `cf109b1` (`2026-12-30`)**

### 上游保留與使用提醒

- `skills/find-a-way/routes.md` 列出之第三方唯讀檢視器與 `r.jina.ai` 等入口僅供公開內容唯讀參考；實際使用仍須遵守各網站條款與本機安全邊界（不繞 CAPTCHA、不輸入帳號、付費文章不讀封存或鏡像）。
- `skills/find-a-way/` 與 `AGENTS-addon.md` 保持上游原貌，零分岔。

### 驗證紀錄（`2026-12-30`）

- `pwsh -NoProfile -File tools/dev_check.ps1`：`check_links.py` `16` 份維護文件 `0` 缺檔、`check_divergence.py` `2/2` 相符、`tests_fork` `6` 項全過。
- `python -m ruff check tools/check_links.py tools/check_divergence.py tests_fork/test_fork_tools.py`：`All checks passed!`
- `cp1252` 模擬（`PYTHONIOENCODING=cp1252`、`PYTHONUTF8=0`）：`check_links.py`、`check_divergence.py` 均 exit `0`。
- `python tools/check_upstream_updates.py --strict`：`No new upstream commits.`、`Triaged through #0.`（upstream issues disabled）。
