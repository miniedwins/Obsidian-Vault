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

===========================================================================

這三個問題正好點出了 Persistent Event Log「**報告上下文（Reporting Context）**」設計的核心邏輯——**為了在多次讀取之間鎖定一致的資料快照，同時避免多個讀取端互相干擾**。

---

### 一、 `01b`：為什麼報告上下文已存在就要中止？新事件不用更新嗎？

**1. 為什麼不能直接更新既有的上下文？** Persistent Event Log 的資料長度通常不小，主機經常需要透過多個 `Get Log Page` 指令（搭配 `LPOU`/`LPOL` 偏移量）分段讀取。而規範中較新的事件是排在較前面（較低的位元組偏移量）的。 報告上下文的作用，就是讓控制器在讀取開始時先「鎖定」這次要回報的事件集合與總長度（例如保留一份快照資料或一組事件指標）。如果讀取到一半允許更新上下文，新事件插進來會導致總長度（`TLL`）與所有後續事件的偏移量位移，讓分段讀回來的資料前後錯亂。

**2. 新事件不會遺失，而是「照常記錄、下次再讀」** 規範明確規定：當報告上下文存在期間，新發生的 Persistent Event **不會**被放進目前這份報告上下文中，但**依然會被控制器正常記錄（logged）下來**。等到目前的上下文被釋放後，下一次建立新的報告上下文時，就能讀取到這些期間新記錄的事件。

**3. 為什麼 `01b` 要直接回傳 `Command Sequence Error`？** 因為 Persistent Event Log 是整個 **NVM Subsystem 共用的全域日誌**，建立上下文的可能是另一個主機連接埠（NVM subsystem port）或帶外管理介面（Management Endpoint）。如果目前已經有一個上下文存在（代表可能正有其他讀取者在分段讀取中，或上一次讀取尚未釋放），`01b` 強行建立新上下文會破壞原本的快照，因此控制器必須中止指令並回傳 **`Command Sequence Error`**。

---

### 二、 `10b`：本來已經有上下文了，執行 Release Context 後會怎樣？

執行 `Action = 10b`（`02h`）後，控制器會進行以下處理：

1. **釋放目前的報告上下文，且不回傳任何資料**：控制器會把當下持有的報告上下文釋放掉，並直接忽略指令中的 `NUMDU`、`NUMDL`、`LPOL`、`LPOU` 欄位，不會回傳任何 Log Page 資料。
2. **日誌本體與新事件不會被刪除**：`10b` 釋放的只是「讀取用的快照狀態（Reporting Context）」，並不是清空日誌；在舊上下文存在期間所記錄下來的新事件依然安全保存在 NVM Subsystem 中。
3. **對後續讀取指令的影響**：
    - 若接著發送 **`00b`（Read Log Data）**：因為已無上下文，控制器會以 **`Command Sequence Error`** 中止。
    - 若接著發送 **`01b`** 或 **`11b`**：控制器會重新建立**新的報告上下文**，將先前在舊上下文期間新記錄的事件也納入這次要回報的集合中（若日誌內容相較上次建立上下文時有變動，Header 中的 `GNUM` 會遞增 1）。
4. **若原本就沒有上下文**：執行 `10b` 不會被視為錯誤，指令一樣會正常完成。
5. **對其他讀取者的潛在影響**：如果原本的上下文其實是別的 Port 或 Management Endpoint 建立且尚未讀完的，執行 `10b` 會把對方的上下文也釋放掉（導致對方後續用 `00b` 讀取失敗，或在結尾比對 `GNUM` 時發現上下文曾遺失而需要重讀）。

---

### 三、 為什麼標準讀取流程是 `11b → 00b → 10b`？

因為 **`11b` 同時解決了「不知道日誌有多長」與「上下文已存在會報錯」這兩個 `01b` 無法處理的痛點**：

1. **第一步 `11b`（Establish Context and Read 512 Bytes of Header）**：
    
    - **先探測總長度**：Persistent Event Log 的總長度會隨事件數量變動，主機一開始並不知道要配置多大的 Buffer 或讀幾次；`11b` 會忽略 `LPOL`/`LPOU`/`NUMDL`/`NUMDU`，固定只回傳 512 bytes 的 Header，讓主機先取得 **`Total Log Length (TLL)`** 與事件總數（`TNEV`）。
    - **安全檢查衝突（不報錯）**：不同於 `01b` 在上下文已存在時會直接回傳錯誤，`11b` 在上下文已存在時**不會中止**，而是回傳 `Successful Completion` 並將 Header 的 **`RCE`（Reporting Context Exists）bit 設為 `1`**，同時透過 `RCPIT` 與 `RCPID` 告訴主機是哪個 Port 或 Management Endpoint 佔用了上下文。若原本沒有上下文，則直接幫忙建立並將 `RCE` 設為 `0`。
    - **記下基準 `GNUM`**：主機在此步驟會先記下 Header 中的 **`Generation Number (GNUM)`**，作為後續分段讀取的完整性檢查基準。 _(註：NVMe Base Spec 2.0 及之後版本強制規定，只要支援 Persistent Event Log，就必須支援 `11b` 動作。)_
2. **第二步 `00b`（Read Log Data）**：
    
    - 取得 `TLL` 後，主機就可以依據單次傳輸上限，搭配 `LPOL`/`LPOU`（通常從 Offset `512` 開始）多次發送 `00b`，把鎖定在上下文中的事件資料分段讀完。
    - 讀完整份日誌後，若屬於分段讀取，主機應再確認一次 `GNUM` 是否與第一步相同；若不同，代表讀取期間上下文曾遺失（例如逾時被回收或發生 Reset），資料可能無效，必須重新讀取。
3. **第三步 `10b`（Release Context）**：
    
    - 資料讀取完畢後，規範要求主機發送 `10b` 釋放報告上下文。這樣既能釋放控制器資源，也能讓後續新的讀取流程看見期間新記錄的事件。

---

🔍 如果您需要實作或除錯，想確認當 `11b` 回傳 `RCE = 1` 時（例如發現是被 Management Endpoint 佔用，或前一次 Host 當機殘留未釋放），主機端實務上該如何決定「等待重試」還是「先發 `10b` 強制釋放」，我可以進一步為您整理判斷邏輯。