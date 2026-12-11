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

==========================================================================

在 NVMe 規範中，**`Set Features (FID 19h)` 並不是直接填入 Bitmask（位元遮罩），而是填入控制器支援列表中的「索引值（Index）」**。

要同時啟用 **NVM Command Set + Zoned Namespace Command Set + Key Value Command Set**，您必須先向控制器查詢這三個指令集的組合位於哪一個 Index，再將該 Index 填入 `Set Features` 中。具體步驟如下：

---

### 步驟一：確認並設定 `CC.CSS`

在啟用控制器（設定 `CC.EN = 1`）之前，確認 `CAP.CSS.IOCSS` 位元為 `1`，並將 **`CC.CSS` 設為 `110b`**（All Supported I/O Command Sets）。

---

### 步驟二：計算目標 Vector 並透過 `Identify (CNS 1Ch)` 查找對應的 Index

1. **計算您需要的 64-bit I/O Command Set Vector 數值**： 根據 **I/O Command Set Vector** 的位元定義：
    
    - **Bit 0 (`NVMCS`)**：`1`（NVM Command Set）
    - **Bit 1 (`KVCS`)**：`1`（Key Value Command Set）
    - **Bit 2 (`ZNSCS`)**：`1`（Zoned Namespace Command Set）
    - **Bits 63:3**：`0`（未選取 `SLMCS`、`CPNCS` 與保留位元）
    
    將上述位元組合起來，目標 Vector 的數值為 **`0x00000000_00000007`**（即二進位 `111b` / 十六進位 `7h`）。
    
2. **查詢控制器支援的組合列表**： 待控制器就緒（`CSTS.RDY = 1`）後，發送 **`Identify` 命令（`CNS = 1Ch`）** 取得 4,096 bytes 的 **Identify I/O Command Set data structure**。
    
    - 該資料結構是一個由最多 512 個 64-bit Vector 組成的陣列（`IOCSC0` ～ `IOCSC511`，每筆 8 bytes）。
    - 請從頭掃描陣列（Bytes 7:0 為 `Index 0h`、Bytes 15:8 為 `Index 1h`，依此類推）：
        - **找到相符項目**：假設控制器在 `IOCSC3`（Bytes 31:24）回傳 `0x00000000_00000007`，那麼您要使用的 **Index 就是 `3h`**。
        - **若找不到相符項目**：如果在遇到數值為 `0h` 的欄位前（代表列表結束），都沒有任何一筆 Vector 同時包含 Bit 0、Bit 1 與 Bit 2，即表示**該控制器不支援同時並存這三種 I/O Command Set**，無法透過 `Set Features` 強行組合。

---

### 步驟三：下達 `Set Features (FID 19h)` 設定該 Index

找到對應的 Index（假設為 `N`）後，送出 Admin 命令 **`Set Features`**，各欄位填法如下：

|欄位|設定值|說明|
|:--|:--|:--|
|**CDW0.OPC**|**`09h`**|Set Features Opcode。|
|**NSID**|**`0h`** 或 **`FFFFFFFFh`**|此 Feature 的 Scope 為 Controller，不可填特定 Namespace ID（否則會回傳 `Feature Not Namespace Specific` 錯誤）。|
|**DPTR**|不使用（填 `0`）|FID `19h` 不使用 Data Buffer。|
|**CDW10.FID** (Bits 07:00)|**`19h`**|指定為 I/O Command Set Profile。|
|**CDW10.SV** (Bit 31)|`0b`（或視需求設 `1b`）|此 Feature 預設即會跨 Power Cycle 與 Reset 保留；若控制器不支援 Saveable 卻設 `1b`，會回傳 `Feature Identifier Not Saveable` 錯誤。|
|**CDW11.IOCSCI** (Bits 08:00)|**`N`**（步驟二查到的 Index）|填入您從 `CNS 1Ch` 陣列中找到的索引值（`0h` ～ `1FFh`）；Bits 31:09 須清為 `0`。|

---

### 注意事項與後續驗證

1. **避免觸發 `I/O Command Set Combination Rejected`（`2Bh`）錯誤**：
    - 不可填入對應 Vector 為 `0h` 的 Index。
    - 若控制器目前已經 Attached 了某個 Namespace，而該 Namespace 的指令集未包含在新的組合 `N` 中，控制器也會拒絕切換並回傳此錯誤。
2. **切換後的 Namespace 探索**： `Set Features` 成功完成後，您可以分別帶入不同的 **Command Set Identifier (`CSI`)** 發送 **`Identify (CNS = 07h)`**，取得各指令集所屬的 Active Namespace ID 列表：
    - `CSI = 00h`：查詢 **NVM** Namespace
    - `CSI = 01h`：查詢 **Key Value** Namespace
    - `CSI = 02h`：查詢 **Zoned Namespace**

🔍 要不要我說明當這三個指令集同時啟用後，在建立或識別各自的 Namespace（如 `CNS 05h`、`CNS 06h` 與 `Namespace Management`）時有哪些欄位差異需要注意？