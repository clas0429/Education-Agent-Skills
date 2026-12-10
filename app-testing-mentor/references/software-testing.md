# 軟體測試方法
依需求建立可觀察的預期結果。功能測試檢查單項行為；整合測試檢查模組協作；端到端測試檢查完整使用流程；驗收檢查是否符合需求。等價類別：合法與不合法輸入；邊界值：限制前後；狀態轉移：例如未完成→完成；探索式測試：依觀察調整下一步；檢核表測試：逐項確認。修正後重測並檢查相關功能是否退化。
工具：優先沿用現有測試；Playwright 可操作瀏覽器並驗證可見結果，Vitest 可測純 JavaScript 邏輯。工具不可用時採人工測試並標示來源。
參考：ISTQB CTFL https://www.istqb.org/certifications/certified-tester-foundation-level ; Playwright https://playwright.dev/docs/best-practices 。本文件為課程改編，非官方教材全文。
