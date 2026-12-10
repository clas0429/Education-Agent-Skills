# Firebase 測試
確認實際採用 Firestore、Realtime Database 或 Authentication 等服務，不強制每個專案使用全部服務。優先使用已設定的 Local Emulator Suite 或隔離測試專案。確認環境指向測試服務後才寫入測試資料。
依需求檢查新增、查詢、更新、刪除、重新整理後持久化、錯誤提示及登入狀態。使用自建測試帳號確認預期的資料隔離與權限；不使用真實帳號或資料。不可為通過測試而放寬規則。若環境不可用，列出人工驗證步驟與 BLOCKED 狀態。模擬器通過不代表正式部署已通過。
參考：https://firebase.google.com/docs/emulator-suite ; https://firebase.google.com/docs/rules/unit-tests
