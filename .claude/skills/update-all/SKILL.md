---
name: update-all
description: Run a full 台股強勢股分析儀表板 refresh — updates all seven tabs (焦點監控, α動能, 回檔型, 當日Super, 股期, 族群, 監控股池) in the correct order in one pass. Equivalent to running update-focus, update-alpha, update-pullback, update-super, update_stock_future, update-group, update-pool in sequence. Use when the user wants one combined update instead of updating tabs individually.
---

# 一次更新全部七個分頁

依序完整跑過焦點監控、α動能、回檔型、當日Super、股期、族群、監控股池七個分頁的更新，等同於依序執行 `update-focus`、`update-alpha`、`update-pullback`、`update-super`、`update_stock_future`、`update-group`、`update-pool` 這七個技能。順序很重要：Super 必須先跑，才能讓當日 super 截圖辨識出的股票即時納入監控池；監控股池必須最後跑，才能套用當天最終、完整的強度資料做5日剔除判斷。股期／族群不涉及強度歷史，排在 super 之後、pool 之前即可，順序對它們本身沒有影響。

## 執行步驟

1. 確認當天各截圖資料夾已備妥（依需要放入即可）。**某分頁的截圖資料夾是空的，就直接略過那個分頁，不用問使用者**：程式會自動跳過（不寫空名單），並在 `docs/history/<日期>.json` 的 `tabs.not_updated` 標記，前端該分頁顯示「未更新」。Super 空的就略過 Super；`super/<日期>/` 與 `update/` 都空的才略過監控股池（不跑❓補記與剔除，池子頁面顯示「未更新」提示）。之後補上截圖、重跑該分頁，標記會自動移除。截圖資料夾佈局為「分類資料夾底下放日期資料夾」：
   - `screenshots/focus/<日期>/`
   - `screenshots/alpha/<日期>/`
   - `screenshots/pullback/<日期>/`
   - `screenshots/super/<日期>/`
   - `screenshots/stock_future_top/<日期>/`（量大股期排行榜截圖，可多張）
   - `screenshots/group/<日期>/overall.jpg`（熱力圖截圖，檔名須為 overall.jpg）
   - `screenshots/update/`（監控股池的補漏截圖，非日期資料夾；檔名建議以股票代號開頭如 `8358.png`，程式會直接採信，若是手機截圖預設檔名如 `S__12345678_0.jpg` 也會自動改用截圖內容 OCR 辨識代號，不強制要求改檔名）
2. 在 `screenshots/` 目錄下執行：
   ```
   python data_processor.py --date <日期>
   ```
   （不加 `--category` 時預設為 `all`，即依序更新全部七個分頁。程式雖然支援省略 `--date`（會 fallback 到系統當下日期），但 Claude 執行時一律要明確帶入 `--date <日期>`，不要依賴這個 fallback——尤其午夜前後系統日期可能已經跳到隔天，但使用者説不定還在補前一天的截圖。日期不明確時先問清楚，不要自己假設今天／明天，詳見 README_SKILLS.txt 第7節。）
3. 這一步在底層依序執行的其實就是 `update-focus` → `update-alpha` → `update-pullback` → `update-super` → `update_stock_future` → `update-group` → `update-pool` 各自的處理邏輯，最後統一寫出 `docs/history/<日期>.json` 與 `docs/today_summary.json`。
4. 若有 `update/` 補漏截圖：依 `update-pool` 技能「`update/` 截圖一律全部視覺核對」一節，把**所有**非代號檔名的截圖（不只 OCR 失敗的）交給同一個視覺判讀 subagent 核對代號。發現 OCR 誤判就改檔名，重跑 `--category pool`，確認後才 commit。
5. 執行完畢後，彙整回報七個分頁各自的檔數（焦點監控／α動能／回檔型／當日Super／股期／族群／監控股池），以及過程中出現的 `[WARN]` 警告（OCR 失敗、代號無法辨識、補漏代號不在監控股池、強度等級與數值推估不一致、族群名稱辨識失敗等），以及視覺核對更正了哪些補漏截圖。
6. 若這次有用到 `update/` 補漏截圖：該日期資料 commit 並 push 到 GitHub 之後，清空 `update/` 裡的截圖檔（規則同 update-pool 技能第 5 步）。
7. 回報最後一行固定附上：`可輸入 /compact 或 /clear 再跑下一個日期`（使用者為了遠端連線會沿用同一個 session，清掉前一天的 context 才不會每輪重送舊紀錄，見 CLAUDE.md 第 4 節）。

## 截圖視覺判讀一律交給 subagent

執行前的截圖視覺覆核、OCR 失敗補救、族群／股期抽查，都**不要在主對話用 Read 開圖**（圖片會留在 context，之後每一輪都重送）。改成把需要看的截圖路徑一次交給**一個** subagent（Explore 或 general-purpose），請它只回傳精簡文字結果，例如：
- super／update：`檔名 → 代號 名稱`（update/ 要列出全部非代號檔名的截圖，不只 OCR 失敗的）
- focus／alpha／pullback 清單：每張圖的代號清單
- stock_future：`排名 代號 期漲幅`
- group overall.jpg：`族群名稱 成交金額 漲跌幅`

主對話拿到文字結果後，再照原本流程（改檔名、`.scratch/` 包裝腳本、`[VISUAL FIX]` 對照）處理。

## 何時改用單一分頁技能

若使用者只提到某一類截圖有更新（例如「我剛截了 alpha 的圖，幫我更新」），改叫對應的單一技能（`update-alpha` 等）即可，不需要跑這個全部更新的技能。
