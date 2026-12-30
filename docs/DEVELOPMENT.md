# DEVELOPMENT

## 本機環境

- Windows 11 原生環境，Python 3.11+（維護工具僅使用標準函式庫）。

## 驗證指令

```powershell
pwsh -NoProfile -File tools/dev_check.ps1
python -m ruff check tools tests_fork
python tools/check_upstream_updates.py --strict
```
