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

==========================================================================

### 1. 一包已經有 `Event 0 ~ Event N`，為什麼還需要 `GNUM`（版號）？

因為 `GNUM`（Generation Number）**不是單一事件的編號，而是「整份日誌快照（Event 0 ~ Event N）」的版本號**。

規範定義 `GNUM` 會在同時滿足以下兩個條件時加 `1`：

1. 控制器建立了一個新的**報告上下文（Reporting Context）**；且
2. 這次日誌的內容**與上一次建立報告上下文時不同**（例如期間有新事件被記錄進來）。

也就是說：

- **在同一個報告上下文有效期間**：無論您分幾次 `Get Log Page` 讀取，裡面的 `Event 0 ~ Event N` 和 `GNUM` 都是鎖定不變的。
- **當換成下一份快照時**：只要日誌內容有變動並重新建立報告上下文，`GNUM` 就會變成下一個版號。

---

### 2. 為什麼 `GNUM_1` 與 `GNUM_2` 會不相同？

在正常分段讀取的情況下，開始前讀到的 `GNUM_1` 與讀完整份日誌後再讀一次的 `GNUM_2` **應該要完全相同**。

只有當您在分段讀取到一半時，發生了**「原本的報告上下文遺失 → 期間又被重新建立新上下文（且日誌內容有變動）」**，`GNUM_1` 和 `GNUM_2` 才會不一樣。常見的原因包括：

1. **讀取逾時**：分段讀取花費太久，超過控制器保留報告上下文的廠商自訂時間，導致舊上下文被回收。
2. **發生 Reset**：讀取途中發生了 NVM Subsystem Reset 或 Controller Level Reset，清除了原本的上下文。
3. **被其他讀取端釋放並重建**：另一個主機連接埠（NVM subsystem port）或帶外管理介面（Management Endpoint）送出 `Release Context`（`10b`）把您原本的上下文釋放掉，接著又建立了新的上下文，且這段期間剛好有新事件寫入導致日誌內容改變。

**如果不檢查 `GNUM` 會發生什麼事？** 假如前半段讀的是 `GNUM = 5` 的 `Event 0 ~ 10`，後半段讀取時剛好重建成 `GNUM = 6`（因為中間插進來 2 筆新事件，導致後面事件的偏移量全部往後移），您拼起來的資料就會漏掉或重複某些事件。因此規範要求主機比對 `GNUM_1` 與 `GNUM_2`，只要不相同，就代表這輪讀到的資料可能已失效，必須捨棄並**重新讀取整份日誌**。

---

💡 如果您正在規劃主機端的讀取或測試流程，我可以幫您整理當 `11b` 發現 `RCE = 1`（已被其他端點佔用上下文）或 `GNUM` 不一致時的具體重試與容錯處理建議。


===========================================================================

### 一、 `GNUM_1` 與 `GNUM_2` 不一樣時，能分別讀取 `GNUM_1` 和 `GNUM_2` 的所有日誌嗎？

**不能，也不需要分別讀取。** 在 NVMe 規範中，**沒有**讓主機指定讀取「某個特定 `GNUM`（例如 `GNUM_1` 或 `GNUM_2`）」的指令參數。

#### 1. 為什麼無法分開讀取 `GNUM_1` 與 `GNUM_2`？

- **系統內只有一份日誌本體**：控制器裡只有一組持續更新的 Persistent Event Log（從 `Persistent Event 0` 到 `Persistent Event N`）。`GNUM`（Bytes `373:372`）只是 Header 裡的一個 16-bit 計數器，每當「建立新的報告上下文」且「日誌內容與上次建立上下文時不同」，它就會加 `1`。
- **`GNUM_1 != GNUM_2` 代表「讀到一半快照失效了」**：當您分多次讀取時，若開始前讀到的 `GNUM_1` 與讀完後再讀的 `GNUM_2` 不一致，代表在這段讀取期間，原本鎖定資料用的**報告上下文可能已經遺失**（例如讀取逾時、發生 Reset，或被其他主機／管理介面釋放並重建），導致前半段與後半段拼起來的資料可能來自不同狀態的快照、內容已經錯亂無效。

#### 2. 遇到不一致時，正確的讀取做法是什麼？

規範明確指出，當 `GNUM_1` 與 `GNUM_2` 不相符時，主機軟體應該**直接捨棄這次讀到一半的資料，並從頭重新讀取整份日誌**：

1. **建立上下文並取得新基準**：發送 `Action = 11b`（Establish Context and Read 512 Bytes of Header），取得目前最新的 **`GNUM_new`** 與總長度 **`TLL`**。（若上一步發現 `RCE = 1` 代表還殘留舊上下文，可視情況先確認或釋放。）
2. **分段讀完所有事件**：透過 `Action = 00b` 搭配 `LPOL`/`LPOU` 偏移量，從 Offset `512` 開始把直到 `TLL - 1` 的事件資料讀完。
3. **再次驗證 `GNUM`**：全部讀完後重讀 Header 中的 `GNUM`，確認它仍然等於 **`GNUM_new`**。只要前後一致，您手上的這份資料就已經是完整且有效的最新日誌（原本在 `GNUM_1` 裡的舊事件只要沒被容量上限淘汰，也都會包含在這份新日誌中，並加上期間新發生的事件）。
4. **釋放上下文**：確認無誤後，發送 `Action = 10b`（Release Context）釋放報告上下文。

---

### 二、 `Log Revision (LREV)` 詳細說明與舉例

#### 1. 定義與位置

**`Log Revision (LREV)`** 位於 **Persistent Event Log Header 的 Byte `16`**。在 NVMe Base Specification Revision 2.3 中，此欄位固定設為 **`03h`**。

#### 2. 管轄範圍：只管「外框結構」，不管「事件內文」

規範把 Persistent Event Log 的版本控制拆成兩層，**`LREV` 只負責第一層（外框）**：

- **`LREV` 涵蓋的範圍（外框）**：
    1. **Persistent Event Log Header（512 bytes 標頭）** 的欄位定義與排列方式；
    2. **Persistent Event Format（每筆事件共通的事件標頭，Event Header）** 的欄位定義與長度計算規則。
- **`LREV` 不涵蓋的範圍（內文）**：
    - 每筆事件裡面 **`Event Data (ED)`** 的內容格式，**不由 `LREV` 管理**，而是由該筆事件標頭 Byte `01` 的 **`Event Type Revision (ETR)`** 各自獨立管理。

#### 3. 實務舉例說明

假設您正在開發一套 NVMe Log 解析器（Parser），讀進來一段二進位資料：

- **範例 A：先看 `LREV = 03h`，才知道「整份日誌的外框怎麼切」** 解析器先讀取 Byte `16`，看到 `LREV = 03h` 後，就能確定外層框架的解析規則：
    
    - Header 總長度是 `LHL + 20` bytes，Bytes `373:372` 是 `GNUM`，Bytes `377:374` 是 `RCI`（報告上下文資訊），Bytes `511:480` 是 `SEB`。
    - 從 Offset `512` 開始的每一筆事件，其事件標頭格式都遵循規範的共通結構：Byte `00` 是 `ET`、Byte `01` 是 `ETR`、Byte `02` 是 `EHL`、Byte `03` 是 `EHAI`（含 Port Identifier Type）、Bytes `15:14` 是 `PELPID`，而這筆事件的總長度固定用 `EL + EHL + 3` bytes 計算。
    - _如果未來 NVMe 新版規範要在 512-byte Header 裡調整既有欄位結構，或修改每筆事件共通標頭的長度算法，屆時就會把 `LREV` 升級（例如變成 `04h`）。_
- **範例 B：同一份 `LREV = 03h` 的日誌裡，不同事件內文各有自己的 `ETR`** 當解析器用 `LREV = 03h` 切出裡面的事件後，要解讀 `Event Data` 時就改看該筆事件的 `ETR`（Byte `01`）：
    
    - 讀到第一筆是 **Timestamp Change Event（`ET = 03h`）**，其標頭顯示 **`ETR = 01h`**，Parser 就知道它的 `Event Data` 是 `Previous Timestamp`（Bytes `07:00`）接 `Milliseconds Since Reset`（Bytes `15:08`）。
    - 讀到第二筆是 **Sanitize Completion Event（`ET = 0Ah`）**，其標頭顯示 **`ETR = 02h`**（因為該事件曾在規範演進中調整過 `Event Data` 欄位定義），Parser 就用 `02h` 版的結構去解讀 `SPROG`、`SSTAT`、`CINFO` 與 `NSID`。
    - **拆開設計的好處**：未來如果只有 `Sanitize Completion Event` 需要擴充新欄位，只要把該事件的 `ETR` 從 `02h` 升成 `03h` 即可；整份日誌的 **`LREV` 依然維持 `03h` 不變**，其他所有事件類型的解析程式完全不用改寫。

---

🔍 如果您需要確認 `LREV` 在更早之前的 NVMe 版本（例如 NVMe 1.4 的 `01h` 或 NVMe 2.0 的 `02h`）與目前 `03h` 之間具體多了哪些欄位，或是想對照某幾種特定事件 `ETR` 的完整 Byte Offset，我可以再幫您整理。

===========================================================================

**Persistent Event Log Page**（Header）中的 **`Timestamp (TSTMP)`** 與 **Persistent Event Format**（單筆事件）中的 **`Event Timestamp (ETSTP)`**，兩者雖然都是 8 bytes 的時間戳記欄位，但在**「記錄的時間點（語意）」**與**「採用的資料結構（是否包含屬性欄位）」**上有明確差異。

---

### 核心差異總覽

|比較項目|Persistent Event Log Page (`TSTMP`)|Persistent Event Format (`ETSTP`)|
|:--|:--|:--|
|**所屬位置**|Persistent Event Log Header（Bytes `27:20`）|單筆事件的 Event Header（Bytes `13:06`）|
|**記錄的時間點**|**建立報告上下文（Reporting Context）當下**的時間|**該筆事件發生當下**的時間|
|**採用的資料結構**|**Figure 415**（Get Features 格式）|**Figure 414**（Set Features 格式）|
|**Bytes `05:00`**|時間值（毫秒）|時間值（毫秒，自 1970-01-01 00:00:00 UTC 起算）|
|**Byte `06`**|**`Timestamp Attribute (TSTMPS)`**（含來源與同步狀態）|**Reserved**（保留）|
|**Byte `07`**|Reserved|**Reserved**（保留）|

---

### 一、 記錄的時間點與用途差異

1. **Persistent Event Log Page — `Timestamp (TSTMP)`（Bytes `27:20`）**：
    - 記錄的是**「建立報告上下文（Reporting Context）時」**的時間戳記。
    - 由於整份日誌只有一個 Header，這個時間點代表的是主機開始讀取這份日誌快照當下的控制器時間基準，方便主機將該次讀取動作與系統時間對齊。
2. **Persistent Event Format — `Event Timestamp (ETSTP)`（Bytes `13:06`）**：
    - 記錄的是**「該筆事件實際發生時」**的時間戳記。
    - 每筆事件各自擁有自己的 `ETSTP`，用來精確標記各事件（如 Firmware Commit、Thermal Excursion、Hardware Error 等）發生的時間點。

---

### 二、 採用的資料結構差異（Figure 415 vs. Figure 414）

1. **Log Page Header 的 `TSTMP` 使用 Figure 415（Get Features 格式）**： 除了 Bytes `05:00` 存放 48-bit 毫秒時間外，**Byte `06` 還帶有 `Timestamp Attribute (TSTMPS)` 欄位**，能讓主機判讀這組時間的可信度與來源：
    
    - **Bits `03:01` — `Timestamp Origin (TSTMPO)`**：
        - `000b`：時間戳記是由最近一次 Controller Level Reset 初始化為 `0h`（此時 Bytes `05:00` 代表自上次 Reset 以來的毫秒數）。
        - `001b`：時間戳記是由主機透過 `Set Features` 初始化（此時 Bytes `05:00` 為設定值加上經過的毫秒數，若超過 \(2^{48}\) 則取模數）。
    - **Bit `00` — `Synch (SYNC)`**：
        - `0b`：控制器自初始化後持續以毫秒為單位計時。
        - `1b`：控制器在特定期間（例如進入非運行電源狀態）可能曾停止計時，時間值可能會少算這段未計數的間隔。
2. **單筆事件的 `ETSTP` 使用 Figure 414（Set Features 格式）**：
    
    - 結構較單純：僅 **Bytes `05:00`** 存放 48-bit 時間值（格式規範定義為自 1970 年 1 月 1 日 00:00:00 UTC 起算的毫秒數），而 **Bytes `07:06` 則皆為 Reserved**，不包含 `TSTMPO` 與 `SYNC` 等屬性旗標。

---

💡 因為事件本身的 `ETSTP` 沒有攜帶是否經歷過重置或電源狀態停止計時的屬性旗標，實務上常會搭配 **Timestamp Change Event（`03h`）** 或 **Power-on or Reset Event（`04h`）** 一起判讀——需要我補充這兩種事件如何協助主機還原或校準歷史事件的時間軸嗎？