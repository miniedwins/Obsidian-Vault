請用 Python + pytest 撰寫磁碟 I/O 資料比對測試，檔名 test_io_read_write_compare.py。

【測試目標】
Slot 0 的待測磁碟，掛載路徑由環境變數 SLOT0_PATH 指定。
只透過檔案系統讀寫，不可直接操作 raw device。

【參數】
- 檔案大小：1 GiB
- Pattern：位元組順序 0x55 0xAA，重複填入
- 寫入/驗證範圍：檔案 30% 位置到檔尾
- 破壞位置：檔案 40% 位置，寫入 4 KiB 的 0x00
- offset 向下對齊 4 KiB，每次 I/O 1 MiB

【步驟】
1. 從 30% 連續寫入 pattern，完成後 fsync
2. 從 30% 讀到檔尾並比對，應全部通過
3. 在 40% 破壞資料並 fsync
4. 再次從 30% 比對，應在第一個錯誤 byte 拋出自訂例外 DataCompareError

【通過條件】
步驟 2 無錯誤，且步驟 4 的錯誤 offset 等於破壞位置。
錯誤訊息需包含 slot、offset（十六進位與百分比）、預期值、實際值。

【其他要求】
- 執行前檢查可用空間，結束後刪除測試檔
- 盡量避免讀到 OS 快取，做不到的平台請說明
- 寫完實際執行一次並附上輸出