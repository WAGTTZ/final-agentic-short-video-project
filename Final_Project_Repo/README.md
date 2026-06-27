# 國立臺南大學資工系 60 秒形象宣傳影片製作流程

> ** 加分項目標示**：本專案為「NUTN CSIE 60-second promotional video」加分主題。

## 👥 專案成員
- 姓名：黃柏智
- 學號：S11259016

## 🛠 使用平台與費用聲明
- **使用平台**：OpenClaw / Hermes Agent (Mock/Dry-run 路徑)
- **零付費 token 完成性聲明**：本專案完全採用預先設計的 Agent 輸出與 JSON Handoff 證明流程，過程無使用任何付費 LLM API、商業 AI 影音生成之付費方案，符合「零付費 token 可完成性」之要求。所有 API keys 與憑證均未上傳。

## 📂 專案目錄與導覽 (如何閱讀 Repo)
本專案依據 Agentic Workflow 拆解為以下目錄：
1. `agents/`：存放 4 個核心 Agent (Planner, Script, Visual, Reviewer) 的 Persona、Prompt 與輸入輸出格式設定。
2. `handoff/`：存放各個 Agent 之間結構化交接的 JSON 資料。
3. `traces/`：存放 `execution_trace.md`，紀錄 Workflow 的執行順序與資料流向。
4. `baseline/`：存放 `single_agent_baseline.md`，比較單一 Prompt 與多代理人協作的差異。
5. `outputs/`：
   - **🎬 短影片檔案**：`final_video.mp4` (實際 60 秒短影片)
   - **📝 素材來源**：`asset_sources.md` (影片素材授權與來源說明)
6. `report/`：存放本作業的最終書面報告 PDF 檔。

## 🎥 最終影片 (Video Output)
- **檔案位置**：[outputs/final_video.mp4](./outputs/final_video.mp4)
- **影片長度**：約 60 秒 (符合 55~65 秒規範)
- 本影片使用 TTSMaker 產生旁白，並結合 AI 生成素材與剪輯軟體完成。