**Timestamp（Feature Identifier `0Eh`）** 用於讓 Host 在 Controller 中設定與讀取時間戳記，Scope 為 **Controller**，且透過 **8 bytes 的 Data Buffer** 傳遞屬性。

### 1. 支援宣告與適用範圍

- **功能宣告**：Controller 透過 Identify Controller 資料結構中 **ONCS（Optional NVM Command Support）** 欄位的 **bit 6（`TSS`, Timestamp Support）** 表示是否支援此 Feature。
- **Controller 支援需求**：在 I/O Controller 與 Administrative Controller 上為 **Optional（`O`）**，在 Discovery Controller 上為 **Prohibited（`P`）**。
- **NVMe-MI 頻外（Out-of-Band）支援**：在 **NVMe-MI 1.2e** 與 **2.0** 中，Management Endpoint 針對 NVMe Storage Device 與 NVMe Enclosure 的 Timestamp（`0Eh`）皆列為 **Optional（`O`）**，可透過頻外 `Get Features` / `Set Features` 存取。
- **使用限制**：規格明定 Timestamp 值**不應**用於安全相關應用。

---

### 2. 資料結構格式（8 Bytes）

- **Set Features（Figure 414）**：
    - **Bytes `05:00`（`TSTMP`）**：設定自 **1970-01-01 00:00:00 UTC** 午夜起算經過的毫秒數（milliseconds，格式依 ISO 8601 規範）。
    - **Bytes `07:06`**：Reserved。
- **Get Features（Figure 415）**：
    - **Bytes `05:00`（`TSTMP`）**：回報目前的時間戳記（毫秒）。若 `TSTMPO` 為 `000b`，代表自上次 Controller Level Reset 以來經過的毫秒數；若為 `001b`，則為 Host 最後一次設定的 Timestamp 加上經過的毫秒數（若總和超過 \(2^{48}\) 則對 \(2^{48}\) 取餘數）。
    - **Byte `06`（`TSTMPS`, Timestamp Attribute）**：
        - **Bits `03:01`（`TSTMPO`, Timestamp Origin）**：`000b` 表示由 Controller Level Reset 初始化為 `0h`；`001b` 表示由 Host 透過 `Set Features` 初始化。
        - **Bit `00`（`SYNC`, Synch）**：`0b` 表示自初始化後以毫秒為單位**連續計時**；`1b` 表示 Controller 在特定區間（例如非運行電源狀態 non-operational power states）可能曾停止計時，因此回報的時間可能少計該段區間。
    - **Byte `07`**：Reserved。

---

### 3. Reset 與電源週期行為

- **Controller Level Reset（CLR）**：各類 CLR 的行為可依實作而異。若某種 CLR 會維持並繼續更新 Timestamp，Controller 也必須一併保留 `Timestamp Origin` 欄位；若不維持，則該 CLR 會將 Timestamp 清除為 `0h`（`TSTMPO` 成為 `000b`）。
- **跨電源週期與 Saveable**：`Current Setting Persists Across Power Cycle and Reset` 屬性為 **No**。但若實作將此 Feature 設為可儲存（saveable）且 Host 儲存了設定值，在後續開機或重置後會還原該儲存值，因此時間戳記有可能出現「往回跳」的現象。

---

### 4. 與 Log Pages 的關聯

- **Persistent Event Log（LID `0Dh`）**：支援 **Timestamp Change Event（Event Type `03h`）**，當 Timestamp 被變更時會記錄變更前的值（`PTSTP`）與自上次 CLR 以來的毫秒數。相對地，一般 **Set Feature Event（Event Type `0Bh`）** 則禁止（`P`）記錄 Timestamp `0Eh`。
- **其他 Log Pages**：如 **FDP Events（LID `23h`）** 與 **Power Measurement（LID `25h`）** 等日誌中的時間戳記欄位，皆直接沿用 Get Features 的 Timestamp 資料結構格式（Figure 415）。

🔍 需要我針對 **NVMe-MI Out-of-Band 測試（如 UNH-IOL Test 9.3 對 Feature 支援一致性的要求）** 或 **Persistent Event Log 的 Timestamp Change Event 欄位細節** 進一步說明嗎？


這三個問題剛好點出了 NVMe Timestamp 機制在實務上最容易混淆的地方，以下依規格書逐一說明：

### 1. Timestamp 是支援 Saveable 才會保留紀錄時間嗎？

**不是，而且「Saveable」與「跨 Reset 保留時間」是兩件不同的事：**

- **支援 Saveable 的行為**：依據規格定義，Timestamp（`0Eh`）在未支援 Saveable 時，跨電源週期與重置的預設持久化屬性為 **No**。若實作選擇讓它支援 Saveable 且 Host 執行了儲存（Save），在後續開機或重置後，Controller 還原的是**「當初儲存的那個靜態數值」**（不會在關機期間繼續計時），因此甚至可能出現時間「往回跳」的現象。
- **不靠 Saveable 也能跨 CLR 保留**：針對不同的 Controller Level Reset（CLR）觸發方式（例如 Host 寫入 `CC.EN=0` 的 Controller Reset），規格允許 Controller 依實作決定是否**維持並持續更新** Timestamp；只要有維持，就必須連同 `Timestamp Origin (TSTMPO)` 欄位一併保留，否則才會將 Timestamp 清除為 `0h`。

---

### 2. 一般如果不設定 Timestamp，Controller 會有基本時間嗎？

**有的，它會以「毫秒計時器」從 0 開始算：**

- 在 Host 尚未透過 `Set Features` 設定 Timestamp（或剛經歷會清除 Timestamp 的 CLR）時，`Timestamp Origin (TSTMPO)` 的狀態會是 `000b`（代表由 CLR 初始化為 `0h`）。
- 此時透過 `Get Features` 讀取 Timestamp，Controller 回報的就會是**「自上次 Controller Level Reset 以來經過的毫秒數」**。
- 需注意的是，如果 Controller 在特定區間（例如 Non-Operational Power States）會暫停計時，回報資料中的 `Synch (SYNC)` 位元就會設為 `1b`，代表這段基本時間可能少算了休眠期間的時間。

---

### 3. 哪一些 Log 需要時間？萬一沒有設定時間呢？

在 NVMe Base Specification 2.3 中，直接引用 Timestamp（`0Eh`）資料結構作為事件或狀態時間戳記的 Log Pages 主要有三個：

1. **Persistent Event Log（`LID 0Dh`）**：
    - **Log Header (`TSTMP`)**：記錄建立讀取上下文（Reporting Context）的時間。
    - **每筆事件 Header (`ETSTP`)**：記錄該筆事件發生當下的時間。
    - **Timestamp Change Event (`03h`)**：記錄修改前的舊時間（`PTSTP`）與距離上次 CLR 的毫秒數（`MSR`）。
    - **Power-on or Reset Event (`04h`)**：記錄各個 Controller 的時間戳記（`CTSTP`），用來協助跨 Controller 之間的時間同步。
2. **FDP Events Log Page（`LID 23h`）**：每筆 FDP 事件的 `Event Timestamp (ETMSP)` 欄位會記錄事件發生當下的 Timestamp 值。
3. **Power Measurement Log Page（`LID 25h`）**：包含停止功耗量測的時間（`SMTS`），以及測得最大區間功耗的時間（`MIPWRT`，需支援 `MIPWRTS`）。

_(註：像 SMART / Health 的 Power On Hours 或 Device Self-test 的 POH，記錄的是累積運作小時數，並不使用 Timestamp `0Eh`。)_

**萬一 Host 沒有設定時間會怎樣？** Controller **不會因此報錯或停止寫入 Log**，這些 Log 依然會正常運作，只是欄位裡填入的會是未設定狀態下的基本時間——也就是**「自上次 CLR 起算的毫秒數」**（`TSTMPO = 000b`）。

不過這會帶來一個解析上的副作用：以 **FDP Events Log Page** 為例，規格書特別提醒，因為 Host 未必會在每次 CLR 後重新設定 Timestamp，所以 Log 裡的事件雖然是依照「實際發生順序」排列，但各筆事件的 `Event Timestamp` 數值本身**不保證呈遞增排序**（可能因為中間發生過 CLR 而歸零重算）。

🔍 如果你在實作或驗證 Log 解析工具，我可以幫你整理 **Persistent Event Log 內 `ETSTP` 與 `TSTMP` 在 CLR 歸零前後的判讀注意事項**，或是確認你們目標 SSD 規格（如 OCP / Datacenter NVMe）對 Timestamp 與 Persistent Event Log 的強制要求。