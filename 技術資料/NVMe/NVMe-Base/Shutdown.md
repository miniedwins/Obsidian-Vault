**是的，這確實是兩種不同的關機機制**。NVMe 基礎規格（Section 3.6）明確定義了兩種關機處理機制：**Controller Shutdown（控制器關機）** 與 **NVM Subsystem Shutdown（NVM 子系統關機）**。

兩者的主要差異如下：

### 1. 觸發方式與影響範圍

- **Controller Shutdown（透過 `CC.SHN`）**：主機透過修改控制器組態中的 `CC.SHN` 欄位（`01b` 代表正常關機，`10b` 代表突發關機），針對**單一控制器**發起關機。若子系統包含多個控制器且電源範圍（`CAP.CPS`）屬於 Domain（`10b`）或整個 NVM 子系統（`11b`），則必須等到該範圍內的所有控制器都完成關機，才算準備好斷電。
- **NVM Subsystem Shutdown（透過 `NSSD` 或 NVMe-MI）**：主機只需對單一控制器的選用屬性 `NSSD.NSSC` 寫入特定數值——`4E726D6Ch`（`"Nrml"`）為正常關機、`41627074h`（`"Abpt"`）為突發關機——即可同時對所屬 Domain（`CAP.CPS = 10b`）或整個 NVM 子系統（`CAP.CPS = 11b`）內的**所有控制器**執行關機。此外，管理端也可透過向 Management Endpoint 發送 **NVMe-MI Shutdown 指令**（指定 `00h` Normal 或 `01h` Abrupt）來觸發相同的子系統關機。

### 2. 狀態回報與優先權

- **狀態區分（`CSTS.ST`）**：兩種關機進度都會透過 `CSTS.SHST` 回報（`01b` 進行中、`10b` 已完成），但主機可藉由 **`CSTS.ST`（Shutdown Type）** 位元區分目前進行的是哪一種：`0` 代表 Controller Shutdown，`1` 代表 NVM Subsystem Shutdown。
- **覆寫與互斥**：單一控制器同一時間只能進行一種關機流程。如果在 Controller Shutdown 進行期間收到 NVM Subsystem Shutdown 請求，**NVM Subsystem Shutdown 會直接覆寫原本的 Controller Shutdown**。反之，當 NVM Subsystem Shutdown 正在進行或已完成時，對 `CC.SHN` 的寫入只會改變欄位值，不會產生任何效果。

### 3. 關機後的恢復方式

- **`CC.SHN` 關機完成後**：只需對該控制器執行 **Controller Level Reset（CLR）** 再重新啟用（將 `CC.EN` 設為 `1`）；若 `CC.EN` 原本已為 `0`，也可以在同一次寫入 `CC` 屬性時將 `CC.EN` 設為 `1` 並將 `CC.SHN` 清除為 `00b` 即可恢復運作。
- **`NSSD` 關機完成後**：一般的 Controller Level Reset **無法**中止或清除 NVM Subsystem Shutdown 狀態，**必須執行 NVM Subsystem Reset**（將 `CSTS.ST` 與 `CSTS.SHST` 清除）後，再重新將 `CC.EN` 設為 `1` 進行初始化，控制器才能繼續處理指令。

### 4. 支援條件

- `CC.SHN` 為控制器基本組態的標準機制。
- `NSSD` 為選用功能（由 `CAP.NSSS` 位元指示是否支援），且規格書建議若 NVM 子系統僅支援單一實體控制器（不含虛擬控制器），則不應支援 NVM Subsystem Shutdown。

💡 如果需要了解 **CAP.NSSES**（Revision 2.0 後新增的 NVM Subsystem Shutdown 增強功能）如何改變 Controller Reset 在子系統關機期間的行為，或是想對照 **Power Loss Signaling（斷電訊號處理）** 與這兩種關機的互動關係，我可以再為您詳細拆解。

==========================================================================

這段規格（Section 3.6）的重點在於明確界定 **NVM Subsystem Shutdown（`NSSD`）的適用條件**：如果一個 NVM 子系統在**不計算虛擬控制器（virtual controllers）**的情況下，不支援超過一個以上的控制器，那麼該子系統就**不應支援 NVM Subsystem Shutdown**。

結合規格中的虛擬化與關機機制，這條規定的原因與架構意義如下：

### 1. 為什麼「1 個 Primary + 多個 Secondary」不算多控制器？

- 在虛擬化增強架構（Virtualization Enhancements，Section 8.2.6）中，**Primary Controller**（例如 PCIe SR-IOV 的 Physical Function）負責透過 `Virtualization Management` 指令動態分配資源給 **Secondary Controller**（例如 SR-IOV 的 Virtual Function），Secondary Controller 本身依賴於所屬的 Primary Controller。
- 由於 Secondary Controller 屬於虛擬化延伸出的從屬控制器，在計算子系統的控制器數量時**不計入**這些虛擬控制器；因此「1 個 Primary Controller 搭配多個 Secondary Controller」的架構，實質上仍被視為單一控制器的子系統，規格書明確指出此類架構不應支援 NVM Subsystem Shutdown。

### 2. 規格背後的連動邏輯

- **Primary 關機即連帶處理 Secondary**：根據 Section 8.2.6 的規範，只要 Primary Controller 發生關機（無論透過 `CC.SHN` 或 `NSSD`），與其關聯的所有 Secondary Controller **就會自動轉入 Offline 狀態**。這代表在只有單一 Primary Controller 的情況下，直接對該 Primary Controller 使用標準的 **`CC.SHN`（Controller Shutdown）** 就已經足夠處理整個裝置的關機流程。
- **`NSSD` 的真正用途**：NVM Subsystem Shutdown 的設計目的是讓主機（或管理端）只需透過單一控制器，就能同時觸發整個 Domain 或整個 NVM 子系統內**所有控制器**的關機。當子系統真正包含多個獨立控制器（且電源範圍 `CAP.CPS` 為 `10b` Domain 或 `11b` NVM Subsystem）時，單靠對某一個控制器執行 `CC.SHN` 並不足以讓整個電源範圍進入可斷電狀態，必須範圍內所有控制器都完成關機才行——這才是需要 `NSSD` 統一協調關機的場景。

🔍 如果您正在確認特定 SSD 實作（例如雙埠 Dual-Port PCIe SSD 或單埠 SR-IOV SSD）是否應該把 `CAP.NSSS` 設為 `1`，我們可以進一步對照 **NVMe-MI 的 Shutdown 指令強制支援條件**或 **`CAP.CPS` 電源範圍設定**。

===========================================================================
**是的，Controller Shutdown 完成後，`CC.EN` 並不會自動被清除為 `0`。**

在 NVMe 規範中，Controller Shutdown 的通知與狀態回報機制如下：

1. **關機由 `CC.SHN` 觸發，而非 `CC.EN`**
    
    - 主機是透過修改 **`CC.SHN`** 欄位（設為 `01b` 代表正常關機，或 `10b` 代表緊急關機）來發起控制器關機。
    - **`CC.EN` 不用於觸發關機**（它是由主機讀寫的位元，將其從 `1` 清為 `0` 的作用是觸發 **Controller Reset**）。
    - 當控制器完成關機處理時，控制器只會將 **`CSTS.SHST` 更新為 `10b`**（並將 `CSTS.ST` 清除為 `0`），**不會**主動去清除 `CC.EN`。
2. **關機完成時，`CC.EN` 可以是 `1` 也可以是 `0`**
    
    - 規範明確指出，只要 `CSTS.ST` 為 `0` 且 `CSTS.SHST` 為 `10b`，**無論 `CC.EN` 的值為何**，控制器都已處於可安全斷電的狀態（媒體處於 shutdown 狀態，且控制器不再處理 Admin 與 I/O 指令）。
    - **維持為 `1` 的情況**：若控制器原本已啟用（`CC.EN = 1`），主機僅設定 `CC.SHN` 發起關機而未清除 `CC.EN`，關機完成後 `CC.EN` 與 `CSTS.RDY` 都會維持為 `1`。規範甚至明確建議，在關機處理進行期間，**不建議**透過清除 `CC.EN`（Controller Reset）來停用控制器，以免影響關機處理所需的時間。
    - **成為 `0` 的情況**：只有在控制器原本就處於停用狀態（`CC.EN = 0`），或是主機在寫入 `CC.SHN` 發起關機的同時主動將 `CC.EN` 清除為 `0`（這會同時觸發 Controller Reset 與 controller shutdown）時，關機完成後的 `CC.EN` 才會是 `0`。

正因為關機完成後 `CC.EN` 不會自動清零，才會有前一段規範區分 `CC.EN = 1`（必須先執行 Controller Level Reset 才能重新初始化）與 `CC.EN = 0`（可直接同時設 `CC.EN = 1` 與 `CC.SHN = 00b`，或先 Reset）的兩種重啟路徑。

💡 需要我進一步整理正常關機（Normal Shutdown）與緊急關機（Abrupt Shutdown）在主機操作步驟上的差異，或是 `CC.EN` 與 `CSTS.RDY` 在這過程中的狀態轉換表嗎？

===========================================================================

# 這段在講什麼

**Controller 完成 shutdown 之後，要怎麼讓它重新開始執行指令。**

前提「shutdown 已完成」是指同時符合：

- `CSTS.ST = 0`：這次是 Controller Shutdown（不是整個 NVM Subsystem Shutdown）
- `CSTS.SHST = 10b`：shutdown 處理完成

## 第一段：依 CC.EN 目前的值分情況

```
Shutdown 完成，想用 CC.EN 讓 controller 重新工作
│
├─ 情況 A：CC.EN 目前是 1
│     1. 必須做 Controller Level Reset，把 CC.EN 清成 0
│     2. 再把 CC.EN 設為 1（初始化流程的一部分）
│
└─ 情況 B：CC.EN 目前是 0（以下二選一）
      ├─ B-1：做 Controller Level Reset，
      │       之後在初始化流程中把 CC.EN 設為 1
      │
      └─ B-2：用「同一次寫入」CC 暫存器：
              CC.EN = 1 且 CC.SHN = 00b
              → controller 收到後把 CSTS.SHST 清為 00b
```

之後的 **「應執行初始化流程（section 3.5）」**，是接在上面的情況後面：重新啟用後，要照初始化流程把 controller 設定好。

兩個容易誤解的地方：

- **B-2 的重點是 "same write"**：`EN` 和 `SHN` 要在一次寫入中同時更新，不能分兩次寫。
- **B-1 的 reset 方式**：`CC.EN` 由 1 變 0 本身就是一種 Controller Level Reset（Controller Reset）。但情況 B 的 `CC.EN` 已經是 0，再寫 0 不會觸發，需要用其他方式，例如 Function Level Reset 或 PCIe reset。

## 第二段：Shutdown 前 Admin Queue 裡未完成的指令

- Host 要不要在 shutdown 前先 abort 所有未完成的 Admin 指令，**由實作自行決定**。
- 但當 controller 回報 shutdown 完成時，Admin Queue 裡**應該只剩 Asynchronous Event Request (AER)** 還沒完成。
- AER 本來就是「先掛著，有事件發生才回覆」，所以留著是正常的。

## 第三段：Shutdown 途中失去聯繫

如果 host 在**還沒拿到下面任何一項**之前，就無法與 controller 通訊：

- 所有未完成指令的 completion，或
- 表示 shutdown 完成的 `CSTS.SHST` 值

那麼**強烈建議**依照 section 9.6 的步驟處理，避免資料損毀。

原因是 host 不知道舊指令到底執行了沒。舉例：

1. Host 透過 Controller A 寫入「舊資料」，還沒收到回覆就斷線
2. Host 改透過 Controller B，在同一位置寫入「新資料」
3. Controller A 上那筆舊的寫入後來才真正執行
4. 結果舊資料**蓋掉**新資料

## 欄位對照

| 欄位          | 意義                                               |
| ----------- | ------------------------------------------------ |
| `CC.EN`     | Host 啟用 (1) 或停用 (0) controller                   |
| `CC.SHN`    | Host 發出 shutdown 通知（00b = 無通知）                   |
| `CSTS.SHST` | Controller 回報 shutdown 狀態（00b 正常、01b 處理中、10b 完成） |
| `CSTS.ST`   | Shutdown 類型（0 = controller、1 = NVM subsystem）    |

==========================================================================

對，我上一則的分法容易讓人誤會。**初始化流程是 A、B-1、B-2 都要走的**，原文最後那句 "The initialization sequence ... should then be executed" 是共同步驟。

差別只在**用什麼方法讓 controller 脫離 shutdown 狀態**，所以應該這樣分：

|目前狀態|需要 Controller Level Reset 嗎？|怎麼把 CC.EN 設為 1|
|---|---|---|
|A：`CC.EN = 1`|**一定要**（藉此把 EN 清成 0）|reset 後再設為 1|
|B-1：`CC.EN = 0`|要|reset 後再設為 1|
|B-2：`CC.EN = 0`|**不用**|同一次寫入 `EN=1`、`SHN=00b`|

```
A、B-1：Controller Level Reset ─────┐
                                    ├─→ 初始化流程 (section 3.5)
B-2：寫 CC (EN=1, SHN=00b)，不 reset ┘
```

所以真正的重點是：

- **`CC.EN = 1` 時只有一條路**：先 reset。
- **`CC.EN = 0` 時多一個選擇**：可以不 reset，直接用一次寫入重新啟用。

另外，上圖的 B-2 是照原文的敘述順序畫的。但初始化流程本身就包含「設定 `CC.EN = 1`」，而且啟用前要先設好 `AQA`、`ASQ`、`ACQ` 等暫存器。因此我的理解是，B-2 實作時應先完成這些啟用前的設定，再做那次寫入，接著等 `CSTS.RDY = 1`，繼續後面的步驟。這段引文沒有明講兩者如何銜接，請對照 section 3.5 確認。

==========================================================================

在 NVMe Base Spec 2.3 與 NVMe-MI Spec 2.0 中，**Normal Shutdown** 與 **Abrupt Shutdown** 的核心差異在於**主機斷電前的等待與清理程序、通知機制，以及復電後的初始化恢復時間**。

以下為兩者的詳細比較：

|比較項目|Normal Shutdown|Abrupt Shutdown|
|:--|:--|:--|
|**斷電前預期行為**|主機預期會給予 Controller 足夠時間完成關機處理後再斷電。|主機在斷電前**可能等待，也可能不等待**關機處理完成。|
|**`CC.SHN` 設定值***(Controller Shutdown)*|`01b`|`10b`|
|**`NSSD.NSSC` 設定值***(NVM Subsystem Shutdown)*|`4E726D6Ch` (`"Nrml"`)|`41627074h` (`"Abpt"`)|
|**NVMe-MI `SHDNTYP`***(Shutdown 指令)*|`00h`|`01h`|
|**主機端發起前準備***(PCIe / Memory-based)*|1. 停止送出新 I/O，**允許未完成指令完成**。2. **刪除所有 I/O SQ 與 CQ**。3. 設定 `CC.SHN`。|1. 僅**停止送出新 I/O 指令**。2. **直接設定 `CC.SHN`**（不需等待舊指令或刪除 I/O Queue）。|
|**AER 非同步事件***(NVM Subsystem Shutdown)*|若 `CSTS.SHST` 為 `00b` 且有未完成的 AER 指令，Controller 必須發出 **`Normal NVM Subsystem Shutdown`** 事件。|不會觸發 `Normal NVM Subsystem Shutdown` 事件，直接對各 Controller 執行 Abrupt Shutdown。|
|**復電後初始化時間**|恢復時間通常較短。|可能觸發最壞情況逾時（`CAP.TO` / `CRTO.CRIMT`），恢復時間通常較長。|

---

### 關鍵差異補充說明

1. **適用場景與主機端佇列清理（PCIe）**
    
    - 執行 **Normal Shutdown** 時，主機應先讓進行中的 I/O 完成，並依序透過 `Delete I/O Submission Queue` 與 `Delete I/O Completion Queue` 清除所有 I/O Queue，最後才觸發關機。進入 PCIe **Runtime D3（RTD3）** 電源狀態時，也必須遵循 Normal Shutdown 的步驟。
    - 執行 **Abrupt Shutdown** 時，主機只需停止提交新的 I/O 指令即可直接設定 `CC.SHN = 10b`，省略等待舊指令與刪除佇列的步驟。
    - _(註：在 Fabrics 架構下，主機在發起關機前是否中止未完成指令則屬於實作選擇。)_
2. **非同步事件通知（Subsystem Shutdown / NVMe-MI）**
    
    - 當透過 `NSSD.NSSC` 或 **NVMe-MI Shutdown** 指令發起 **Normal NVM Subsystem Shutdown** 時，所有 `CSTS.SHST = 00b` 且掛有未完成 Asynchronous Event Request（AER）的 Controller，在進入關機前都必須先向主機回報 `Normal NVM Subsystem Shutdown`（Immediate Event `00h`）。
    - **Abrupt NVM Subsystem Shutdown** 則無此強制事件通知，直接令各 Controller 開始進行緊急關機程序。
3. **復電後的開機延遲影響**
    
    - 由於 Abrupt Shutdown 較為倉促，規格在定義 `CAP.TO` 與 `CRTO.CRIMT` 時特別指出：發生 **Abrupt Shutdown** 後，再次啟用 Controller（`CC.EN` 從 `0` 轉 `1` 至 `CSTS.RDY` 轉 `1`）可能會達到最壞情況的等待時間（worst-case time）。在 Forced Quiescence 的比較中也提到，Abrupt Shutdown 完成並重新上電後的恢復時間通常比 Normal Shutdown 更長。
4. **兩者的共同點（狀態與斷電計數）**
    
    - 無論是 Normal 還是 Abrupt Shutdown，在關機處理進行中（`CSTS.SHST = 01b`），Controller 皆可將進行中的指令以 `Commands Aborted due to Power Loss Notification` 狀態碼中止；完成後都會將 `CSTS.SHST` 設為 `10b`（Controller Shutdown 時 `CSTS.ST = 0`；NVM Subsystem Shutdown 時 `CSTS.ST = 1`），代表媒體已進入 `shutdown` 狀態、可安全斷電。
    - 若主機在 `CSTS.SHST` 尚未變成 `10b` 前就斷電，無論先前發起的是哪一種 Shutdown，都會導致 SMART / Health Log 中的 **`Unexpected Power Losses`**（舊稱 Unsafe Shutdowns）計數器遞增。

💡 如果你想進一步了解 **Power Loss Signaling（PLN / PLA）** 的 Forced Quiescence 與 Emergency Power Fail 跟這兩種 Shutdown 在狀態轉移上的互動與優先權，我可以幫你整理對照表。

===========================================================================

以下直接依據 **NVMe Base Specification Rev 2.3** 與 **NVMe-MI Specification Rev 2.0** 的原文條文，列出 **Abrupt Shutdown** 與 **Normal Shutdown** 在規格上有明文區別的項目與原文引述：

---

### 1. 斷電前是否等待關機完成的預期（NVMe Base Spec 2.3 — Section 3.1.4.5, Figure 41 `CC.SHN`）

規格在 `CC.SHN`（Shutdown Notification）欄位定義兩者的根本差異在於主機斷電前是否等待 Controller 完成關機：

- **值定義**：`01b` = Normal shutdown notification；`10b` = Abrupt shutdown notification。
- **原文引述**：
    
    > _"For a normal controller shutdown, it is expected that the controller is given time to process the controller shutdown before power is removed. For an abrupt shutdown, the host may or may not wait for the controller shutdown to complete before power is removed."_
    

---

### 2. PCIe 主機端發起 Shutdown 前的 Queue 清理程序（NVMe Base Spec 2.3 — Section 3.6.1）

在 Memory-based Controller Shutdown（PCIe）流程中，**Normal** 要求主機先等現有指令完成並刪除所有 I/O Queue；**Abrupt** 則只需停止送出新 I/O 指令即可直接觸發：

- **Normal Controller Shutdown 原文引述**：
    
    > _"The host should perform the following actions in sequence for a normal controller shutdown:_ _1. If the controller is enabled (i.e., CC.EN (refer to Figure 41) is set to ‘1’):_ _a. Stop submitting any new I/O commands to the controller and allow any outstanding commands to complete;_ _b. If the controller implements I/O queues, then the host should delete all I/O Submission Queues, using the Delete I/O Submission Queue command (refer to section 5.3.4)..._ _c. If the controller implements I/O queues, then the host should delete all I/O Completion Queues, using the Delete I/O Completion Queue command (refer to section 5.3.3); and_ _2. The host should set the Shutdown Notification (CC.SHN) field (refer to Figure 41) to 01b to indicate a normal controller shutdown operation."_
    
- **Abrupt Shutdown 原文引述**：
    
    > _"The host should perform the following actions in sequence for an abrupt shutdown:_ _1. If the controller is enabled (i.e., CC.EN is set to ‘1’), then stop submitting any new I/O commands to the controller; and_ _2. The host should set the Shutdown Notification (CC.SHN) field (refer to Figure 41) to 10b to indicate an abrupt shutdown operation."_
    
- **PCIe D3 電源狀態限制**：進入 D3 狀態時僅允許使用 Normal Shutdown 程序：
    
    > _"For entry to the D3 power state (refer to the PCI Express Base Specification), the shutdown steps outlined for a normal controller shutdown should be followed."_
    

_(註：在 Fabrics 的 Message-based Controller Shutdown（Section 3.6.2）中，規格只區分 Property Set 寫入 `CC.SHN = 01b` 或 `10b`，並未區分上述 Queue 刪除步驟。)_

---

### 3. NVM Subsystem Shutdown 的觸發值與 AER 事件通知（NVMe Base Spec 2.3 — Section 3.1.4.20 Figure 56, Section 3.6.3.1, Section 3.6.3.2, Figure 156）

在 NVM Subsystem 層級，**Normal** 會在關機前強制對掛有未完成 AER 的 Controller 發出 `Normal NVM Subsystem Shutdown` 事件，而 **Abrupt** 沒有此事件通知要求：

- **`NSSD.NSSC` 暫存器寫入值**（Figure 56）：
    
    > _"A write of the value 4E726D6Ch ("Nrml") to this field initiates a normal NVM Subsystem Shutdown..."_ _"A write of the value 41627074h ("Abpt") to this field initiates an abrupt NVM subsystem shutdown..."_
    
- **Normal NVM Subsystem Shutdown 強制發出 AER 原文引述**（Section 3.6.3.1 / 3.6.3.2）：
    
    > _"For each controller in the NVM subsystem for this normal NVM Subsystem Shutdown, if:_ _• CSTS.SHST is set to 00b; and_ _• An outstanding Asynchronous Event Request command exists,_ _then the controller shall issue a Normal NVM Subsystem Shutdown event prior to shutting down the controller."_
    
- **Abrupt NVM Subsystem Shutdown 原文引述**（Section 3.6.3.1 / 3.6.3.2）： 僅定義由 `NSSD.NSSC = 41627074h ("Abpt")` 或 NVMe-MI Shutdown 指令觸發各 Controller 進行 Abrupt Shutdown，**未定義對應的 AER 事件**。

---

### 4. NVMe-MI Shutdown 指令（NVMe-MI Spec 2.0 — Section 5.11, Figure 127）

NVMe-MI Shutdown 指令透過 `SHDNTYP`（`00h` = Normal、`01h` = Abrupt）區分，規格對兩者的處理條文如下：

- **Normal 原文引述**：
    
    > _"Upon receipt of a Shutdown command specifying a Normal NVM Subsystem Shutdown, then for each Controller in the NVM Subsystem:_ _• if:_ _o CSTS.SHST is cleared to 00b on that Controller; and_ _o An outstanding Asynchronous Event Request command exists on that Controller (refer to the NVM Express Base Specification),_ _then the Controller shall issue a Normal NVM Subsystem Shutdown event prior to shutting down the Controller (refer to the NVM Express Base Specification);_ _• a normal shutdown is initiated on the Controller as specified by the NVM Express Base Specification."_
    
- **Abrupt 原文引述**：
    
    > _"Upon receipt of a Shutdown command specifying an Abrupt NVM Subsystem Shutdown, then for each Controller in the NVM Subsystem an abrupt shutdown is initiated as specified by the NVM Express Base Specification."_
    

---

### 5. 復電／重新啟用時的 Controller Ready Worst-Case Timeout（NVMe Base Spec 2.3 — Section 3.1.4.1 Figure 36 `CAP.TO`, Section 3.1.4.21 Figure 57 `CRTO.CRIMT` & `CRTO.CRWMT`）

規格在定義 Controller 重新啟用（`CC.EN` 從 `0` 轉 `1` 至 `CSTS.RDY` 轉 `1`）的最大等待時間時，明確點名 **abrupt shutdown** 是會觸發最壞情況逾時（worst-case time）的情境之一（Normal Shutdown 並未列於此）：

- **`CAP.TO` 原文引述**（Figure 36）：
    
    > _"This worst-case time may be experienced after events such as an abrupt shutdown, loss of main power without shutting down the controller, or activation of a new firmware image; typical times are expected to be much shorter."_
    
- **`CRTO.CRIMT` 與 `CRTO.CRWMT` 原文引述**（Figure 57）：
    
    > _"This worst-case time may be experienced after events such as an abrupt shutdown or activation of a new firmware image; typical times are expected to be much shorter."_