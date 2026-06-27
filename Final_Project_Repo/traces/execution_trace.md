# Multi-Agent Workflow Execution Trace (Mock Run)

- **專案名稱**：NUTN_CSIE_60s_Promo
- **執行平台**：OpenClaw / Hermes Agent (離線/模擬執行路徑)
- **核心目標**：完成國立臺南大學資工系 60 秒宣傳影片之企劃、腳本、分鏡與審查。
- **費用聲明**：採用零付費 (Zero-paid) 模擬路徑，無使用付費 LLM API。

---

## 執行流程紀錄 (Workflow Log)

### [Step 1] Planner Agent 執行
- **輸入資料**：
  - `Theme`: "國立臺南大學資訊工程學系 60 秒形象宣傳影片"
  - `Target`: "高中生、新生、家長"
- **處理動作**：依據 60 秒總時長，劃分 6 個場景結構，定義各場景目標。
- **輸出結果**：寫入並交接 `handoff/01_planner_output.json`。

### [Step 2] Script Agent 執行
- **輸入資料**：讀取 `handoff/01_planner_output.json`。
- **處理動作**：依據場景時長限制，撰寫對應的口播旁白與字幕，控制總字數避免超時。
- **輸出結果**：寫入並交接 `handoff/02_script_output.json`。

### [Step 3] Visual Agent 執行
- **輸入資料**：讀取 `handoff/02_script_output.json`。
- **處理動作**：分析旁白，設計具體的分鏡畫面（Visual Plan）與拍攝/素材建議（B-roll）。
- **輸出結果**：寫入並交接 `handoff/03_visual_output.json`。

### [Step 4] Reviewer Agent 執行
- **輸入資料**：讀取 `handoff/03_visual_output.json`。
- **處理動作**：
  - 檢查影片時長是否落在 55~65 秒區間（確認通過）。
  - 檢查資訊真實性，避免虛構宣傳（確認通過）。
  - 檢查版權與肖像權合規性。
- **輸出結果**：寫入並完成最後確認 `handoff/04_reviewer_feedback.json`。

---

## 資料流向追溯 (Trace Summary)
本專案最終影片的結構完全奠基於 `01_planner_output.json`；影片旁白與字幕源於 `02_script_output.json`；畫面剪輯與拍攝導引則嚴格遵循 `03_visual_output.json` 的規劃。整體流程無無限循環（No infinite loops），限制於 1 輪審查後核准。