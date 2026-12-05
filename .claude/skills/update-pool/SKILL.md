---
name: update-pool
description: Refresh the cumulative 監控股池 (watch pool) tab of the 台股強勢股分析儀表板 dashboard — applies the update/ folder's supplemental per-stock screenshots to the strength history, then re-runs the ❓ missing-data marking and the 5-consecutive-day-without-a-strong-signal removal rule. This tab accumulates over time and is NOT scoped to one date. Use when the user wants to refresh the watch pool independently.
---

# 更新「監控股池」分頁

監控股池是**累加型**分頁：股票一旦透過 `update-super` 被納入，就會持續留在池中，直到連續5個交易日都沒有出現偏強/極強才會被剔除。它不像其他四個分頁那樣對應某個 `screenshots/<日期>/pool/` 截圖資料夾，而是根據每檔股票的歷史強度紀錄自動維護。

## 執行步驟

1.（選用）把個別股票的補漏截圖放進 `screenshots/update/`——用於當某檔股票當天沒有 super 截圖、但你仍想更新它的相對強度歷史時使用。若沒有要補資料，這個資料夾留空即可。檔名最好是股票代號開頭（例如 `8358.png`），程式會直接採信；如果是手機截圖預設檔名（例如 `S__12345678_0.jpg`），程式也會自動改用截圖內容 OCR 辨識代號，不需要手動改檔名，但辨識信心不如檔名可靠。
2. 在 `screenshots/` 目錄下執行：
   ```
   python data_processor.py --category pool --date <日期>
   ```
   `<日期>` 預設為今天，格式 `YYYY-MM-DD`；這裡的日期只用來標記「今天沒有資料的股票」該記為❓，不影響監控池成員本身跨日期累積的性質。但 Claude 執行時仍要明確帶入 `--date <日期>`、不要依賴預設值——尤其午夜前後系統日期可能已經跳到隔天，但使用者説不定還在補前一天的截圖，帶錯日期會讓當天原本有資料的股票被誤記成❓。日期不明確時先問清楚（詳見 README_SKILLS.txt 第7節）。
3. 這個指令會依序：
   - 掃描 `screenshots/update/` 補漏截圖，更新對應股票的相對強度歷史
   - 對監控池中「今天完全沒有 super/update 截圖」的股票，標記強度為未更新（❓）
   - 套用「連續5個交易日無偏強/極強 → 標示警示，隔天仍未轉強才正式剔除」的規則
   - 重新輸出 `docs/today_summary.json`（監控股池分頁一律用最新狀態，不寫入 `docs/history/`）
4. 執行完畢後，回報：目前監控股池共有幾檔股票、有幾檔本次被標記⚠即將剔除、有幾檔被正式剔除。
5. **清空 `update/`**：這批補漏截圖的資料併入、且該日期的資料已 commit 並 push 到 GitHub 之後，刪除 `screenshots/update/` 裡的所有截圖檔（只刪檔案、保留資料夾本身），避免下次執行時被重複讀取。還沒 commit／push 前不要刪——若需要還原重跑，還要用到這些截圖。回報時說明刪了幾個檔案。

## `update/` 截圖一律全部視覺核對（不只 OCR 失敗的）

OCR 常把監控股讀成另一個**真實存在**的代號（實例：3105→2105、2308→2208、8996→2006、3037→2027、3017→2017、2313→5212、8431→8121），這種誤判不會出現「無法辨識」的警告，強度會默默寫到錯的股票，正確的監控股則一直記成❓。因此每次有 `update/` 截圖時：

1. 跑完 `update-pool`（或 `update-all`）後，把 `update/` 裡**所有**檔名不是代號格式的截圖路徑，一次交給**一個** subagent，只回傳 `檔名 → 代號 名稱`。
2. 和程式採用的代號清單（`[update 補漏] N 檔: [...]`）以及 `[WARN]` 逐張比對。視覺結果跟 OCR 不同的，照下面的「失敗截圖」流程改成正確的代號檔名。
3. 有任何修正就重跑一次 `update-pool`。確認每檔監控股都對到自己的截圖，而且沒有非池內代號被寫入後，才 commit／push。
4. 回報時列出 OCR 誤判被更正的截圖（`OCR 代號 → 正確代號 名稱`）。

程式端的防護：OCR 讀出的代號若**不在監控股池**，程式會印 `[WARN] ... 不在監控股池，疑似誤判，已略過`（附上池中相近代號），不寫入強度。這只是第一道防線，誤判成另一檔池內股票時擋不住，所以上面的視覺核對仍然必做。若使用者確實要補一檔非池內股票，請把截圖改名成代號檔名（例如 `1216.jpg`）；檔名指定的代號會直接採信。

## 前端顯示順序（watchout pool 分頁）

排序在前端 `docs/index.html` 的 `sortPoolList()` 處理（不是 `data_processor.py`），因為它依網頁上目前選擇的「資料日期」而定：

1. **出現的分頁數越多越前面**：該股票在所選日期出現在 alpha power、stock future、Focus、Circle group（任一族群的成分股明細）、pullback 這 5 個分頁中的幾個。
2. **五日強度黃色星星越多越前面**：五日強度中顯示偏強／極強（黃色 ★）的天數。
3. 以上都相同時，維持 `build_pool_list()` 原本的順序（當日強度 → 代號）。

每列的分頁標籤也依 alpha power → stock future → Focus → Circle group → pullback 的順序顯示。切換「資料日期」下拉選單時，分頁數會依該日期重新計算，排序可能跟著改變。

## 注意事項

- 建議每天**最後**才執行這個分頁（或直接用 `update-all`），確保套用的是當天最終、完整的強度資料，剔除規則判斷才會準確；若在 `update-super` 之前就執行，尚未處理的股票當天會暫時被記成❓，等 `update-super` 或下次執行 `update-pool` 時會自動修正。
- 這個分頁沒有自己的股票代號清單截圖，新股票只會透過 `update-super` 自動加入，或用 `pin-stock` 手動加入，`update-pool` 本身不會新增監控池成員。
- 若 `screenshots/update/` 裡有檔名不是代號格式的截圖，且截圖內容也辨識不出有效代號（例如截圖模糊、代號被裁掉），或 OCR 讀出的代號不在監控股池（疑似誤判），會印出 `[WARN]` 並略過該檔。視覺核對發現 OCR 讀錯的截圖也一樣處理。**不要請使用者手動改檔名**，改由 Claude 自己處理（同 `update-super` 的做法）：
  1. 把所有失敗截圖的路徑一次交給**一個** subagent（Explore 或 general-purpose），請它 Read 開圖、用視覺讀出公司名稱下方的股票代號，只回傳 `檔名 → 代號 名稱` 清單。不要在主對話直接 Read 截圖（見 CLAUDE.md 第 4 節）。
  2. 把該截圖**複製**一份到 `screenshots/update/<代號>.<原副檔名>`（若這個代號當天已經有其他截圖成功涵蓋，不必重複複製）。
  3. 重跑一次 `update-pool`，確認新複製的檔名被正確採信、警告消失。
  4. 確認無誤後，把原本那張辨識失敗、檔名非代號格式的截圖從 `update/` **刪除**（內容已保留在新複製的正確檔名檔案裡，留著只會在之後每次重跑時重複觸發同樣的 `[WARN]`）。
  5. 回報時列出每張失敗截圖對應到哪支股票（代號＋名稱）。
- 若出現 `[WARN] ... 都對應到代號 X，兩張的相對強度表會合併`：代表 `update/` 裡有兩張截圖（通常一張是檔名已是代號的舊截圖、一張是後來新拍的手機預設檔名截圖）OCR 出同一個代號。程式會把兩張的相對強度表**合併**（同一天以較晚處理到的那張覆蓋，不會整份互相蓋掉），不會漏資料，但建議還是清理掉：請 subagent 開兩張截圖比對日期範圍（只回傳各自涵蓋的日期區間），通常較舊的那張只到比較早的日期、較新的那張涵蓋到最新日期；確認後把較新那張**改名成代號檔名**取代舊檔（例如 `mv 8358.jpg 8358_stale_<日期>.jpg.bak && mv S__xxx.jpg 8358.jpg`，用 `.bak` 副檔名讓程式忽略它、但不真的刪除，留個備份），下次重跑就不會再出現這個警告。
