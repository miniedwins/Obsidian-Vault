
## 任務
研究 SANBlaze Python API，設計一個可執行讀寫 I/O 測試的 Python 函式，
並將函式程式碼與使用說明寫入 /home/vlun/apacer/doc/sanblaze.md。

## 參考資料
1. API 原始碼：/usr/local/lib/python3.14/site-packages/sanblaze
2. 範例腳本：/virtualun/rest/scripts（只讀參考，不要修改）
3. 官方文件：http://192.168.1.65/documentation/pydoc/sanblaze/docs/initiator_workloads/creatingiotest.html

文件與原始碼不一致時，以原始碼為準，並在文件中註明差異。

## 函式需求
- 支援讀取、寫入、寫入後讀回比對
- 可設定的參數（依 API 實際支援情況調整）：
  目標裝置、起始 LBA、測試範圍、區塊大小、Queue Depth、
  循序/隨機、執行時間、資料 pattern
- 回傳結果：成功或失敗、IOPS、頻寬、錯誤資訊
- 包含參數檢查、錯誤處理、逾時處理，結束或失敗時停止並清除測試
- 目標裝置必須明確指定，不可有預設值

## 文件內容（sanblaze.md）
1. 概述與前置條件
2. 函式定義與完整程式碼
3. 參數表（名稱、型別、預設值、說明）
4. 回傳值與例外
5. 用到的 SANBlaze API（附原始碼檔案路徑）
6. 使用範例：循序讀取、隨機寫入、寫入後比對
7. 注意事項與限制

使用繁體中文撰寫，API 名稱與程式碼保留英文。

## 限制
- 只使用原始碼中確實存在的類別與方法，不可自行猜測
- 任何參考資料無法讀取時，先告訴我，不要用推測內容代替
- 寫入測試會破壞資料，未經我確認不可在實體裝置上執行
- 若 sanblaze.md 已存在，保留原有內容，只新增或修改相關段落