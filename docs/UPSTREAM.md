# UPSTREAM

- **上游倉庫**：[`kevintsai1202/muse-find-a-way`](https://github.com/kevintsai1202/muse-find-a-way)
- **基準水位**：見 [`../tools/upstream_baseline.json`](../tools/upstream_baseline.json)

## 同步步驟（merge，不 rebase）

```powershell
git fetch upstream main
git merge --no-ff upstream/main
pwsh -NoProfile -File tools/dev_check.ps1
```

同步後更新 `tools/upstream_baseline.json` 並核對 `docs/DIVERGENCE.md`。
