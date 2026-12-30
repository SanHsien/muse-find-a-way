# 路線圖

> 本 repo 後續工作的單一真相源。做完一項，就在同一個 commit 刪掉那一列；新工作只加在這裡。

## 現況

`2026-12-30` fork 自 `kevintsai1202/muse-find-a-way`（`1cd80f6`，PR 0，issue 0［upstream issues 已停用］），完成採納前靜態掃描、技能 frontmatter 與連結契約測試、Windows CI、CodeQL 與三水位追蹤。

## 近期：可以直接動手

| 項目 | 為什麼 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |

## 中期：等條件成立再做

| 項目 | 觸發條件 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 審查上游新增 commit／PR | `Upstream check` 轉紅 | 更新 `docs/DECISIONS.md`、`docs/UPSTREAM.md` 與 `tools/upstream_baseline.json`；重跑靜態安全掃描 | 維護者 | `.github/workflows/upstream-check.yml` |

## 刻意不做

| 不做什麼 | 理由 | 什麼情況下重新考慮 |
| --- | --- | --- |
| 將 `routes.md` 視為可繞過付費牆或 CAPTCHA 的授權 | 技能與本機安全規範皆明訂只讀公開內容、只走正門 | 永不放寬 |

## 維護方式

自有 fork，直推 `main`（不對上游開 PR）。改動後跑 `pwsh -NoProfile -File tools/dev_check.ps1`。
