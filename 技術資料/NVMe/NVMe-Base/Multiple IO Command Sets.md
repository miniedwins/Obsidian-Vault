是的，在 NVMe 架構中，「控制器支援（Supported）」與「目前啟用（Enabled）」是兩個不同的概念。

在多指令集（Multiple I/O Command Sets）的環境下，一個控制器硬體上可能同時支援多種 I/O 指令集（例如同時支援 NVM 與 ZNS），但受限於資源或組態配置，控制器不一定能讓所有指令集同時運作，或者主機只打算使用其中某幾種。因此，**必須由主機明確選擇並「啟用」特定指令集（或指令集組合）**；未被啟用的指令集即使控制器本身支援，在執行 `CNS 07h` 等操作時仍會被視為未啟用/不支援而回傳 `Invalid Field in Command`。

---

### 設定 Enabled / Not Enabled 的兩層機制

主機是透過以下兩個步驟來決定哪些 I/O Command Set 處於 **Enabled** 狀態：

#### 第一層：控制器配置暫存器 `CC.CSS`（決定運作模式）

在控制器啟用之前（即 `CC.EN` 必須為 `0` 時），主機需先讀取 `CAP.CSS` 確認支援能力，並在 **Controller Configuration (`CC`, Offset `14h`) 的 `CSS` 欄位（Bits `06:04`）** 進行設定：

- **`000b`（NVM Command Set）**：僅啟用 **NVM Command Set**（`CSI = 00h`）。
- **`110b`（All Supported I/O Command Sets）**：進入多指令集模式，具體啟用哪些指令集交由第二層的 **Feature Identifier `19h`** 決定。
- **`111b`（Admin Command Set only）**：**不啟用任何 I/O Command Set**（僅支援 Admin Command Set）。

_(註：若 `CC.CSS` 設為非 `110b` 的值，第二層的 `FID 19h` 將不具任何效果。)_

---

#### 第二層：透過 `Set Features` 設定 `I/O Command Set Profile`（`FID 19h`）

當 `CC.CSS` 設為 **`110b`** 並將控制器啟用（`CC.EN = 1` 且 `CSTS.RDY = 1`）後，主機必須透過以下流程來實際啟用指定的 I/O Command Set 組合：

1. **查詢支援的指令集組合（`Identify` 指令，`CNS 1Ch`）**： 主機先發送 `CNS = 1Ch`（Identify I/O Command Set data structure）的 `Identify` 指令。控制器會回傳一個包含最多 512 個組合（`IOCSC0`～`IOCSC511`）的陣列，每個組合是一個 64-bit 的 **I/O Command Set Vector**，利用對應位元標示該組合中「同時啟用」了哪些指令集：
    
    - Bit 0：`NVMCS`（NVM Command Set）
    - Bit 1：`KVCS`（Key Value Command Set）
    - Bit 2：`ZNSCS`（Zoned Namespace Command Set）
    - Bit 3：`SLMCS`（Subsystem Local Memory Command Set）
    - Bit 4：`CPNCS`（Computational Programs Command Set）
2. **選取並啟用目標組合（`Set Features` 指令，`FID 19h`）**： 主機接著發送 **`Set Features`** 指令，將 Feature Identifier 設為 **`19h`（I/O Command Set Profile）**，並在 **Command Dword 11 的 `IOCSCI`（I/O Command Set Combination Index，Bits `08:00`）** 填入想啟用的組合索引值（例如 `0h` 代表套用 `IOCSC0`，`1h` 代表套用 `IOCSC1`）。
    

---

### 啟用後的行為判定

- **已啟用（Enabled）**：只有在目前選定的 `IOCSCI` 組合向量中，對應位元為 `1` 的 I/O Command Set 才算處於 Enabled 狀態。
- **未啟用（Not Enabled）**：凡是未包含在該組合內的 I/O Command Set，控制器會將其視為不支援。此時若主機以該 CSI 發送 `Identify CNS 07h`，就會被中止並回傳 `Invalid Field in Command`（同理，若嘗試掛載屬於未啟用指令集的 Namespace，則會回傳 `I/O Command Set Not Enabled`）。
- **切換限制與查詢**：如果控制器目前已經掛載了某個 Namespace，而主機透過 `FID 19h` 切換的新組合卻不包含該 Namespace 所屬的指令集，控制器會回傳 `I/O Command Set Combination Rejected` 拒絕切換。主機隨時可透過 **`Get Features`（`FID 19h`）** 從 CQE Dword 0 的 `IOCSCI` 欄位讀取目前啟用的組合索引。

📌 想進一步了解 `Identify` 指令中 **`CNS 1Ch`（查看組合向量）** 的實際位元配置範例，或是 **`FID 19h` 切換組合失敗時的錯誤處理條件**嗎？我可以繼續為您展開說明。