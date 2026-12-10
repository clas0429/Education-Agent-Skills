# APP Basic Testing Mentor v1.3.0
學生優先、Excel 驅動的 APP 基本測試。只需系統規格書及目前程式，不要求需求定義書或額外測試套件。
## 安裝
將完整 app-basic-testing-mentor 資料夾安裝至 Agent 支援的 Skills 目錄。Codex 可使用專案 .agents/skills/ 或使用者層級支援目錄；請依實際版本確認。舊版備份至 Skills 掃描目錄之外，避免同名衝突。重新開啟對話確認可讀取 SKILL.md。
## 使用
「請使用 app-basic-testing-mentor Skill，依照我的系統規格書及目前程式，產生完整 Excel 操作測試檢核表，讓我自行測試。」
填寫後：「請讀取我的 Excel 檢核表，協助處理失敗及不會操作的項目，完成重測及驗收報告。」
遇到不會操作：「請詳細說明 TC-001 要點哪裡。」仍不會再請 AI 協助操作。Chrome/Firebase 工具可選，缺少時按需引導安裝。
## 輸出
 testing/APP操作測試檢核表.xlsx、testing/acceptance-report.md。若無 Excel 生成能力則提供 CSV 或 Markdown 並說明。附帶 Excel 是版型，不是實際專案測試結果。
