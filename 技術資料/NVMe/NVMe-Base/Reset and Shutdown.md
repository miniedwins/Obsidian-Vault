
在 NVMe Base Specification Rev 2.3 與 NVMe-MI Specification Rev 2.0 中，**Shutdown** 與 **Reset** 的設計目的、對媒體與指令的影響，以及兩者之間的互動規則皆有明確區隔。

### 核心差異總覽

|比較面向|Shutdown（關機處理）|Reset（重置）|
|:--|:--|:--|
|**主要目的**|在**預期斷電**或切換電源狀態（如 PCIe D3）前，有秩序地將媒體置於 `shutdown` 狀態以安全斷電。|將 Controller 或 NVM Subsystem 狀態**清除並恢復至初始／閒置狀態**（如重設佇列、從 `CSTS.CFS` 錯誤恢復、啟用新韌體），準備重新初始化。|
|**媒體最終狀態**|媒體進入 **`shutdown` 狀態**（`CSTS.SHST = 10b`），表示可安全斷電。|CLR 完成後若無進行中或已完成的 NVM Subsystem Shutdown，Controller 可**重新初始化媒體**供使用（`usable`）。|
|**Controller 層級觸發**|主機寫入 **`CC.SHN`**（`01b` Normal / `10b` Abrupt）。|**Controller Reset**（`CC.EN` 從 `1` 清為 `0`）、Cross-Controller Reset 或傳輸層特定重置（如 FLR）等 CLR。_(註：`CC.EN` 不用於關機。)_|
|**Subsystem 層級觸發**|主機寫入 **`NSSD.NSSC`**（`"Nrml"` / `"Abpt"`）或 **NVMe-MI `Shutdown`** 指令（Opcode `0Ch`）。|主電源上電、寫入 **`NSSR.NSSRC`**（`"NVMe"`）、**NVMe-MI `Reset`** 指令（Opcode `07h`）或廠商特定事件。|
|**NVMe-MI 指令回應**|**`Shutdown` 指令**：須等待所有 Controller 完成關機（`CSTS.SHST = 10b` 且 `CSTS.ST = 1`），並**會回傳 Response Message**。|**`Reset` 指令**（Reset NVM Subsystem）：成功後直接執行重置，**不傳送 Success Response**。|

---

### 關鍵行為差異

1. **對進行中指令與佇列（Queues）的處理**
    
    - **Controller Level Reset (CLR)**：Controller 會立即停止處理所有未完成的 Admin 與 I/O 指令、**刪除所有 I/O SQ 與 CQ**、重置 Admin SQ/CQ，並將非持久性屬性與 Feature 重設為預設值，完成後 `CSTS.RDY` 清為 `0`。除了透過 `CC.EN` 觸發的 Controller Reset 外，其餘 CLR 都會使 Controller 立即與主機失去通訊，無法回報任何 Abort 或更新 CQE。
    - **Shutdown**：Normal Controller Shutdown 時，主機應先讓進行中指令完成並刪除所有 I/O Queue 後再設定 `CC.SHN`；Abrupt Shutdown 則停止送出新 I/O 後直接設定 `CC.SHN`。在關機進行中（`CSTS.SHST = 01b`），Controller 可將進行中的指令以 `Commands Aborted due to Power Loss Notification` 狀態碼中止；在 Fabrics 架構下，發起 Controller Shutdown 後，Controller 只會處理 Fabrics 指令並停用 Keep Alive 計時器。
2. **對頻外管理（NVMe-MI Out-of-Band）的影響**
    
    - **CLR**：不影響該 Controller 關聯的 Controller Management Interface、PCIe Port 或 Management Endpoint；除非服務該請求的 Management Endpoint 本身被重置，否則頻外管理指令仍獨立運作。
    - **NVM Subsystem Reset**：會重置整個 NVM Subsystem，包含所有 PCIe / 2-Wire Port、2-Wire 元件、Management Endpoint 與 Controller Management Interface，所有未完成的 Command Slot 視為收到隱式 Abort（不回傳 Abort Response）。_(註：NVMe-MI 還定義了僅重置管理端點或介面的 Management Endpoint Reset、2-Wire Reset 與 PCIe Reset。)_
    - **Shutdown**：對頻外存取 FRU Information Device 及不需存取媒體的指令無影響；但若在 `CSTS.SHST = 01b` 或 `10b` 期間處理了需要存取媒體且設有 `Ignore Shutdown (ISH) = 1` 的頻外 Admin 指令，會使媒體脫離 `shutdown` 狀態（若之後在未回到 `shutdown` 狀態前斷電，將使 `Unexpected Power Losses` 計數遞增）。

---

### Reset 與 Shutdown 的交互順序與恢復規則

- **先 Shutdown 再 Reset（建議順序）**：NVMe-MI 規格明確建議，Management Controller 在對 NVM Subsystem 發起 Reset 之前，應先對所有 NVMe Controller 執行 Shutdown。反之，在 NVM Subsystem Shutdown **進行中（`CSTS.SHST = 01b`）** 時，不建議發起 NVM Subsystem Reset 或 Power Cycle，因為這會中止關機程序並可能延長後續復電就緒的時間。
- **Reset 能否中止 Shutdown**：
    - **NVM Subsystem Reset**：會強制中止進行中的 Controller Shutdown 與 NVM Subsystem Shutdown，並將所有 Controller 的 `CSTS.SHST` 清為 `00b`、`CSTS.ST` 清為 `0`。
    - **其他類型的 CLR**（如 `CC.EN` 清 `0`）：**不得中止**進行中的 NVM Subsystem Shutdown；且當 `CAP.NSSES = 1` 時，這類 CLR 也不會改變 NVM Subsystem Shutdown 的 `CSTS.ST` 與 `CSTS.SHST` 狀態。
- **Shutdown 完成後必須靠 Reset 才能恢復運作**：
    - **Controller Shutdown 完成後**（`CSTS.ST = 0, CSTS.SHST = 10b`）：若 `CC.EN = 1`，必須先執行 CLR 再將 `CC.EN` 設為 `1`；若 `CC.EN = 0`，則可執行 CLR 後啟用，或在同一筆寫入中同時將 `CC.EN` 設為 `1` 並將 `CC.SHN` 清為 `00b`。
    - **NVM Subsystem Shutdown 完成後**（`CSTS.ST = 1, CSTS.SHST = 10b`）：無論 `CC.EN` 為何，都**必須先執行 NVM Subsystem Reset**，之後才能將 `CC.EN` 設為 `1` 重新初始化並執行指令。

💡 如果你想進一步確認 `CSTS.SHST`、`CSTS.ST` 與 `CC.EN` 在不同 Reset 條件（例如 `CAP.NSSES = 0` vs `1` 或 Cross-Controller Reset）下的完整狀態轉換細節，我可以幫你整理對照表。