**Persistent Event Log Specific Parameter Field** 位於 `Get Log Page` 指令 `CDW10` 的 `LSP`（Log Specific Parameter，bits `14:08`）欄位中。其完整欄位結構如下：

- **Bits `14:10`**：Reserved（保留）。
- **Bits `09:08` — `Action (ACT)`**：指定控制器在處理此 `Get Log Page` 指令時，對**報告上下文（Reporting Context）**與資料讀取所執行的動作。

---

### 一、 前置概念：什麼是報告上下文（Reporting Context）？

- **作用**：報告上下文是控制器建立的廠商自訂資訊（例如直接保存當下的日誌頁面資料，或一組指向待回報事件的指標），用來鎖定此輪讀取所要回報的日誌內容。
- **隔離新事件**：在報告上下文存在期間，系統新發生的事件仍會被記錄下來，但**不會**被加入到既有的報告上下文中。
- **保留與釋放條件**：控制器應持續保留該報告上下文，直到發生以下任一情況：
    1. 收到 `Action` 設為 `10b`（`02h`，Release Context）的 `Get Log Page` 指令；
    2. 發生 NVM Subsystem Reset 或 Controller Level Reset；
    3. 經過一段足以讓主機讀取完日誌資料的廠商自訂時間。
- **分段讀取的資料一致性檢查**：若主機無法用單一 `Get Log Page` 指令讀完整份日誌，應在建立上下文後、讀取其餘資料前先讀取 Header 中的 **Generation Number（`GNUM`）**，並在讀完整份日誌後再次比對 `GNUM`。若前後數值不一致，代表讀取期間報告上下文可能已遺失、資料可能無效，主機應重新讀取。

---

### 二、 `Action (ACT)`（Bits `09:08`）四種值詳細解析

#### 1. `00b` — Read Log Data（讀取日誌資料）

- **行為**：從現有的報告上下文中，依據 `Get Log Page` 指令的 **`LPOU`** 與 **`LPOL`** 欄位所指定的位址（偏移量）開始，回傳 Persistent Event Log Page 資料。
- **錯誤處理**：若控制器目前**沒有**已建立的報告上下文，控制器必須中止指令並回傳狀態碼 **`Command Sequence Error`**。

#### 2. `01b` — Establish Context and Read Log Data（建立上下文並讀取日誌資料）

- **行為**：控制器依序執行以下步驟：
    1. 決定 Persistent Event Log Page 資料的總長度；
    2. 決定此輪要在日誌資料中回報的事件集合；
    3. 建立一個報告上下文，用來儲存待回報日誌資料的描述資訊並追蹤後續的讀取存取。 完成建立後，控制器即從 **`LPOU`** 與 **`LPOL`** 指定的偏移量開始回傳日誌資料。
- **錯誤處理**：若控制器目前**已經存在**報告上下文，控制器必須中止指令並回傳狀態碼 **`Command Sequence Error`**。

#### 3. `10b` — Release Context（釋放上下文）

- **行為**：釋放控制器目前持有的報告上下文（若有的話）。
- **無上下文時的處理**：若控制器當時沒有任何報告上下文，此指令**不會**被視為錯誤。
- **資料與參數處理**：此動作**不回傳任何** Persistent Event Log Page 資料，控制器會直接忽略 `NUMDU`、`NUMDL`、`LPOL` 與 `LPOU` 欄位。主機在讀完整份日誌後，應發送此 Action 來釋放上下文。

#### 4. `11b` — Establish Context and Read 512 Bytes of Header（建立上下文並讀取 512 Bytes 標頭）

- **支援確認**：主機可透過 `Supported Log Pages`（`LID 00h`）中對應 `0Dh` 的 `LID Specific Parameter` bit 0（**`ECRH`**）確認是否支援此動作（NVMe Base Spec 2.0 及之後版本若支援 Persistent Event Log，此 bit 必須設為 `'1'`）。
- **行為**：控制器會決定日誌資料長度與待回報的事件集合，並依當下是否已存在報告上下文分為兩種情境：
    - **情境 A（原先不存在報告上下文）**：建立新的報告上下文，從 Offset `0h` 起回傳 **512 bytes 的 Persistent Event Log Header**，將 Header 中的 **`Reporting Context Exists (RCE)`** bit 設為 `'0'`，並回傳 `Successful Completion`。
    - **情境 B（原先已存在報告上下文）**：不重新建立，直接從 Offset `0h` 起回傳 **512 bytes 的 Persistent Event Log Header**，將 Header 中的 **`Reporting Context Exists (RCE)`** bit 設為 `'1'`（主機可透過 Header 中的 `RCPIT` 與 `RCPID` 得知上下文是由哪個 NVM subsystem port 或 Management Endpoint 所建立），並回傳 `Successful Completion`。
- **欄位忽略與緩衝區注意**：無論 `LPOL`、`LPOU`、`NUMDL`、`NUMDU` 設定為何，控制器都會**忽略**這四個欄位並固定回傳 512 bytes 的 Header；因此主機應確保資料緩衝區至少配置 **512 bytes**，以避免發生資料損毀。

---

### 三、 實務建議：為什麼通常先用 `11b` 再用 `00b`？

在實務上，由於 Persistent Event Log 的總長度（`TLL`）是變動的，且可能已有其他主機或帶外管理介面（Management Endpoint）先建立了報告上下文，主機通常會先發送 **`Action = 11b`** 取得 512 bytes Header（藉此檢查 `RCE` 是否衝突，並取得 `TLL` 與 `GNUM`），接著搭配 **`Action = 00b`** 分段讀取 Offset 512 之後的事件資料，最後以 **`Action = 10b`** 釋放上下文。

🔄 需不需要我幫您把這套 `11b → 00b → 10b` 的讀取流程，整理成包含 `CDW10`～`CDW14` 實際數值設定與 `GNUM` / `RCE` 檢查邏輯的步驟對照表？