# CSV 輸出規則
每列一個案例，編號唯一；依規格及20項基礎檢核建立所有適用案例，不限筆數。使用 templates/APP操作測試檢核表.csv 的表頭。初始狀態為未測試，實際結果、測試方式、修正及重測欄留空。狀態可填未測試、通過、失敗、不會操作、不適用、受阻；不適用及受阻須記原因。測試方式可填學生自行、AI提示後學生操作、AI協助、同儕。保留原始紀錄，更新另存版本。

## 編碼及格式（必須）
UTF-8 with BOM（utf-8-sig，檔首 EF BB BF）、逗號分隔、CRLF 換行。使用標準 CSV writer 處理逗號、雙引號與欄位內換行，不手動拼接。不使用或安裝任何第三方生成套件。避免公式注入：對以 =、+、-、@ 或控制字元開頭的非可信文字加單引號作為文字保護；不將學生輸入當公式。輸出後以 utf-8-sig 重新讀取，核對 BOM、表頭、每列欄數、案例數及中文內容。CSV 不含下拉選單、條件格式或公式統計。

## Python 標準函式庫範例
```python
import csv
from pathlib import Path
out = Path('testing/APP操作測試檢核表.csv')
out.parent.mkdir(parents=True, exist_ok=True)
# headers 為範本表頭，rows 為依實際規格建立並完成文字保護的案例列。
# 若檔案已存在，先改用新版本檔名。
with out.open('x', encoding='utf-8-sig', newline='') as f:
    w = csv.writer(f, lineterminator='\r\n')
    w.writerow(headers)
    w.writerows(rows)
assert out.read_bytes().startswith(b'\xef\xbb\xbf')
with out.open(encoding='utf-8-sig', newline='') as f:
    data = list(csv.reader(f))
assert data[0] == headers and len(data) == len(rows)+1
assert all(len(r)==len(headers) for r in data)
```
若無 Python，可用現有 Node.js 標準函式庫寫入 BOM 與正確跳脫的 CSV；不安裝套件。Excel 若未自動辨識，使用資料 → 從文字/CSV，選 UTF-8（65001）與逗號。填寫後另存 CSV UTF-8，避免 ANSI 編碼。
