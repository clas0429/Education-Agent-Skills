# APP Basic Testing Mentor v1.3.1
學生優先、CSV 驅動的 APP 基本測試。只需系統規格書及目前程式，不要求需求定義書或額外測試套件。
## 安裝
將完整 app-basic-testing-mentor 資料夾安裝至 Agent 支援的 Skills 目錄。Codex 可使用專案 .agents/skills/ 或使用者層級支援目錄；請依實際版本確認。舊版備份至 Skills 掃描目錄之外，避免同名衝突。重新開啟對話確認可讀取 SKILL.md。
## 使用
「請使用 app-basic-testing-mentor Skill，依照我的系統規格書及目前程式，產生完整 CSV 操作測試檢核表，讓我自行測試。」
填寫後：「請讀取我的 CSV 檢核表，協助處理失敗及不會操作的項目，完成重測及驗收報告。」
遇到不會操作：「請詳細說明 TC-001 要點哪裡。」仍不會再請 AI 協助操作。Chrome/Firebase 工具可選，缺少時按需引導安裝。
## 輸出
 testing/APP操作測試檢核表.csv、testing/acceptance-report.md。CSV 採 UTF-8 BOM，無需第三方套件。若無法寫檔則提供 Markdown 並說明。附帶 CSV 是空白欄位範本，不是實際專案測試結果。

## 開啟及儲存
使用 Excel 開啟 CSV；若顯示亂碼或欄位未分開，使用「資料 → 從文字/CSV」選 UTF-8（65001）及逗號。填寫後另存 CSV UTF-8（逗號分隔），保留原始檔。CSV 不支援下拉選單、顏色或多工作表。
