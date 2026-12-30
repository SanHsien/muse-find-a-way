# 分岔登記表

本檔登記本 fork（`SanHsien/muse-find-a-way`）對**上游持有檔案**的每一筆修改。新增的維護檔案不算分岔，清單見 [`FORK.md`](../FORK.md)。

本表由 [`tools/check_divergence.py`](../tools/check_divergence.py) 機器強制檢查（每列固定 5 欄）。

| 上游檔案 | 上游原狀 | 本 fork 狀態 | 為什麼分岔 | 跟進上游時怎麼處理 |
| --- | --- | --- | --- | --- |
| `README.md` | 上游繁體中文說明。 | 頂部新增 fork 來源與維護文件入口，保留上游全文。 | 公開標明 fork 來源與驗證方式。 | 上游更新正文時人工合併，保留頂部 fork 區塊。 |
| `README.en.md` | 上游英文說明。 | 頂部新增英文 fork notice 與維護文件連結，保留上游全文。 | 與 `README.md` 同步揭露來源。 | 上游更新英文正文時人工合併，保留頂部 fork notice。 |
