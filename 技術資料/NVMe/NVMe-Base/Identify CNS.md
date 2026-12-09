在 **NVM Express Base Specification (Revision 2.3)** 中，Identify 指令（Opcode `06h`）透過 Command Dword 10 的 **CNS（Controller or Namespace Structure）** 欄位來決定要回傳哪一種資料結構。**CNS `05h`、`06h`、`07h`、`08h`** 皆為支援多重 I/O Command Set（或獨立於 Command Set 之外）的**強制支援（Mandatory）**結構，主要差異在於查詢對象（Namespace 或 Controller）以及是否相依於特定的 **CSI（Command Set Identifier）**：

|CNS 值|規範名稱|查詢對象|需指定 NSID|需指定 CSI (CDW11)|規範章節|
|:--|:--|:--|:-:|:-:|:--|
|**05h**|I/O Command Set specific Identify Namespace data structure|單一 Namespace（相依於特定 I/O Command Set）|**是**|**是**|5.2.13.2.5|
|**06h**|I/O Command Set specific Identify Controller data structure|當前 Controller（相依於特定 I/O Command Set）|否|**是**|5.2.13.2.6|
|**07h**|I/O Command Set specific Active Namespace ID list|作用中的 NSID 清單（依特定 I/O Command Set 過濾）|**是**|**是**|5.2.13.2.7|
|**08h**|I/O Command Set Independent Identify Namespace data structure|單一 Namespace（與 I/O Command Set 無關的共通屬性）|**是**|否|5.2.13.2.8|

---

### 各 CNS 值詳細說明

1. **CNS = `05h`（特定 I/O Command Set 的 Identify Namespace 資料結構）**
    
    - **用途**：針對指定的 `NSID`，回傳與 `CDW11.CSI` 所指定之 I/O Command Set 相關的 Identify Namespace 資料結構（例如 NVM、ZNS 或 Key Value 各自專屬的 Namespace 屬性）。
    - **行為細節**：
        - 若 `NSID` 為作用中（Active），則回傳對應結構；若為未啟用（Inactive）的 NSID，則回傳全零（zero-filled）的資料結構。
        - 若該 Namespace 所屬的 I/O Command Set 不支援所指定的 `CSI` 資料結構，控制器會以 `Invalid Field in Command` 中止指令。
        - 若控制器支援 Namespace Management 且 `NSID` 設為 `FFFFFFFFh`，則回傳所有以此 `CSI` 格式化之 Namespace 共用的能力欄位（非能力欄位則填 `0h`）；若不支援 Namespace Management，控制器可回報 `Invalid Namespace or Format`。
2. **CNS = `06h`（特定 I/O Command Set 的 Identify Controller 資料結構）**
    
    - **用途**：針對正在處理此指令的控制器，回傳與 `CDW11.CSI` 所指定之 I/O Command Set 相關的 Identify Controller 資料結構。
    - **行為細節**：
        - 各 I/O Command Set 規範可選擇性定義此結構；若該 `CSI` 沒有定義專屬的 Identify Controller 資料結構，控制器會回傳全零資料結構。
        - 若 Host 請求控制器不支援的 I/O Command Set，控制器會以 `Invalid Field in Command` 中止指令。
3. **CNS = `07h`（特定 I/O Command Set 的 Active Namespace ID 清單）**
    
    - **用途**：回傳一個最多包含 **1,024 個**作用中（Active）`NSID` 的清單（依遞增順序排列），且**僅包含**與 `CDW11.CSI` 指定之 I/O Command Set 相關聯的 Namespace。
    - **行為細節**：
        - 回傳的 `NSID` 皆大於指令中所指定的 `NSID` 值；Host 可將 `NSID` 設為 `0h`，以取得從 `1h` 開始的清單。
        - 若 `NSID` 設為 `FFFFFFFEh` 或 `FFFFFFFFh`，控制器應以 `Invalid Namespace or Format` 中止指令；若指定的 `CSI` 不被支援或未啟用，則以 `Invalid Field in Command` 中止。
4. **CNS = `08h`（獨立於 I/O Command Set 的 Identify Namespace 資料結構）**
    
    - **用途**：針對指定的 `NSID`，回傳與任何特定 I/O Command Set **無關**的共通 Namespace 屬性結構（Figure 335）。
    - **包含欄位**：涵蓋 `NSFEAT`（如揮發性寫入快取是否存在、是否為旋轉式儲存媒體、UID 重用規則）、`NMIC`（共享／分散式 Namespace 能力）、`ANAGRPID`（ANA Group ID）、`NSATTR`（唯寫保護狀態）、`NVMSETID`、`ENDGID`、`MAXKT` 與 `RGRPID` 等跨 Command Set 通用的資訊。
    - **行為細節**：若 `NSID` 為 Inactive 則回傳全零；若 `NSID` 設為 `FFFFFFFFh` 且支援 Namespace Management，則回傳適用於所有 Namespace 的共通能力欄位（其餘欄位清為 `0h`）。

---

💡 你如果想看這四個 CNS 在 **Controller 初始化階段** 的標準呼叫順序（例如搭配 `CNS 1Ch` 與 `FID 19h` 啟用多重 I/O Command Set），或是對比傳統的 `CNS 00h` / `01h` / `02h`，我可以接著幫你整理流程。

===========================================================================

以前 NVMe SSD 大多只用同一套讀寫規則（NVM 指令集），但現在一顆 SSD 可以同時支援**好幾種不同的 I/O 指令集**（例如傳統的區塊讀寫 NVM、分區儲存 ZNS、鍵值儲存 Key-Value 等，規格書用 **CSI** 編號來區分它們）。

`Identify CNS = 5 / 6 / 7 / 8` 就是讓主機（Host）在「多種指令集並存」的情況下，能精準查詢 SSD 資訊的四個指令：

---

### 一句話看懂四者的差別

- **CNS = 5：查「某個特定指令集」底下的單一 Namespace 細節** 主機同時指定 **Namespace 編號（NSID）** 和 **指令集（CSI）**，問 SSD：「_這個空間在這套指令集下的專屬規格是什麼？_」 （如果該 Namespace 還沒啟用，SSD 會回傳全 0。）
    
- **CNS = 6：查「某個特定指令集」底下的控制器（Controller）能力** 主機只指定 **指令集（CSI）**（不用填 NSID），問 SSD：「_這顆控制器在這套指令集下，支援哪些專屬功能或參數？_」 （如果該指令集沒有特別定義控制器資料結構，SSD 就回傳全 0。）
    
- **CNS = 7：列出「某個特定指令集」目前有啟用的 Namespace 清單** 主機指定 **指令集（CSI）**，問 SSD：「_請給我一份清單，告訴我目前有哪些已啟用的 Namespace 是屬於這套指令集的？_」 （清單依編號由小到大排列，一次最多回傳 1,024 個。）
    
- **CNS = 8：查「不分指令集、大家共通」的單一 Namespace 基本資料** 主機只指定 **Namespace 編號（NSID）**（不用填 CSI），問 SSD：「_不管它用哪種指令集，這個 Namespace 最共通的基本屬性是什麼？_」 （例如：是否為唯讀保護、有沒有共享、屬於哪個 NVM Set 或 Endurance Group、ANA 群組編號等共通資訊。）
    

---

### 簡單記憶法

- **5、6、7** 都要挑「**指令集（CSI）**」：**5** 查單一空間、**6** 查控制器、**7** 查空間清單。
- **8** **不用挑指令集**，專門查所有空間**共通**的基本屬性。

💡 如果你想了解實務上主機開機時會怎麼把 `CNS 5/6/7/8` 跟傳統的 `CNS 0/1/2` 搭配使用，我可以幫你畫一個簡短的查詢順序對照。

===========================================================================

這三個疑問非常直覺，剛好點出 NVMe 規格書命名與欄位設計上容易讓人誤會的地方。逐一拆解如下：

---

### 1. CNS = 5：是每個 NS 都有專屬支援的不同命令嗎？

不是「同一個 NS 支援好幾套命令」，而是**「不同 NS 可以各自綁定不同的 I/O 指令集，因此規格參數的格式不同」**。

- **一個 NS 只會對應「唯一一套」I/O 指令集**：在建立 Namespace 時就已經固定了它屬於哪一種指令集（例如 `NS 1` 是傳統的 NVM 區塊讀寫、`NS 2` 是 ZNS 分區儲存、`NS 3` 是 Key-Value），在它的生命週期內不會改變。
- **為什麼 CNS = 5 還要填 CSI？** 因為不同指令集的 Namespace，需要回報的規格欄位完全不同（例如 NVM 需要 LBA 大小，Key-Value 則沒有 LBA 概念）。所以當主機用 `CNS = 5` 查詢某個 `NSID` 的詳細規格時，必須在 `CDW11.CSI` 指明要用哪一套指令集的格式來解讀。如果填錯了（該 NS 綁定的指令集不支援你指定的那套 `CSI` 資料結構），控制器就會直接回報 `Invalid Field in Command` 中止指令。

---

### 2. CNS = 6：是在查控制器支援哪些指令（Opcode）嗎？

**不是**，這裡很容易被字面誤導！

- **CNS = 6 查的是「控制器在該指令集下的專屬參數／上限」**：它回傳的是針對某個 `CSI` 的 _Identify Controller 資料結構_，用來放該指令集才有的控制器級限制或參數（例如 NVM 指令集的 `VSL`、`WZSL`、`WUSL`、`WZDSL` 等單筆傳輸上限）。如果某套指令集沒有定義專屬的控制器參數，CNS = 6 甚至會直接回傳全 `0`。
- **真正查「支援哪些指令」的地方在別處**：
    - 要查控制器支援哪幾套 **I/O 指令集（以及哪些能同時啟用）**，用的是 **Identify CNS = `1Ch`**。
    - 要查控制器在該指令集下**具體支援哪幾個指令（Opcode）**，則要透過 `Get Log Page` 去讀取 **Commands Supported and Effects Log Page（Log ID `05h`）**。

---

### 3. CNS = 7：明明是要「列出清單」，為什麼還要指定一個 NSID？

這是最容易覺得奇怪的地方——在 `CNS = 7`（以及 `CNS = 02h`、`10h`）裡，指令中的 **`NSID` 欄位並不是「指定單一目標」，而是當作「分頁查詢的起始游標（門檻值）」**。

- **為什麼需要游標？** 因為 Identify 指令回傳的資料緩衝區固定是 **4 KB（4,096 bytes）**，而一個 NSID 佔 4 bytes，所以**單次最多只能裝下 1,024 個 NSID**。
- **運作方式（`>` 大於過濾）**： 規格規定，`CNS = 7` 會回傳**嚴格大於（greater than）** 你在指令裡填的 `NSID`、依遞增順序排列的 Active NSID 清單（最多 1,024 筆）：
    1. **第一次查詢**：主機把 **`NSID` 設為 `0h`**，就能拿到從 `1h` 開始的前 1,024 個已啟用 NSID。
    2. **超過 1,024 個 NS 時怎麼辦？**：如果系統有超過 1,024 個 Namespace，主機就把第一批拿到的**最後一個 NSID**（例如 `1024`）填進下一道 `CNS = 7` 指令的 `NSID` 欄位，控制器就會接著回傳大於 `1024` 的下一批清單，直到全部拿完為止。
    3. **不可填廣播值**：因為它是數值比較的起點，所以不能填 `FFFFFFFEh` 或 `FFFFFFFFh`，填了會直接回報 `Invalid Namespace or Format` 錯誤。

---

💡 如果你想把這幾個容易混淆的查詢指令（`CNS 5/6/7/8/1Ch` 與 `Log Page 05h`）整理成一張開發或除錯用的速查對照，我可以再幫你濃縮成簡易流程。

===========================================================================

在 NVMe 規範中，**Identify 指令回傳的資料結構固定為 4,096 bytes（4 KB）**，而 **CNS = `05h`** 與 **CNS = `06h`** 的欄位內容會依照主機在 `CDW11.CSI` 指定的 I/O 指令集而有所不同。

以下以最常見的 **CSI = `00h`（NVM Command Set，Revision 1.2）** 為例，完整列出規格書定義的回傳結構欄位：

---

### 1. CNS = `05h`（CSI = `00h`）：特定指令集的 Namespace 資料結構

_(I/O Command Set Specific Identify Namespace Data Structure, Figure 118)_

這個結構主要呈現**擴充保護資訊（Protection Information / Storage Tag）**、**擴充 LBA 格式（ELBAF）**，以及**讀寫／釋放的最佳效能對齊建議**，是傳統 `CNS 00h` 之外的進階細項：

|Byte 位移|欄位縮寫|欄位名稱與呈現資訊說明|
|:--|:--|:--|
|**07:00**|`LBSTM`|**Logical Block Storage Tag Mask**：End-to-End 保護資訊中 Storage Tag 的位元遮罩。|
|**08**|`PIC`|**Protection Information Capabilities**：回報 Namespace 支援的保護資訊能力（例如是否支援 Qualified PI Format `QPIFS`、Copy 指令 Storage Tag 檢查讀取 `STCRS`、16b Guard Storage Tag `PISTS16B`）。|
|**09**|`PIFA`|**Protection Information Format Attribute**：保護資訊格式屬性，透過 `STMLA` 欄位說明 Storage Tag 遮罩支援的粒度（Bit 級、Byte 級或不支援遮罩）。|
|**11:10**|—|Reserved（保留欄位）。|
|**267:12**|`ELBAF0` ~ `ELBAF63`|**Extended LBA Format 0~63 Support**（每組 4 bytes）：對應 `CNS 00h` 中的 `LBAF0`~`LBAF63`，補充定義每種格式的保護資訊類型（`PIF`：16b / 32b / 64b Guard 或 Qualified Type `QPIF`）與 Storage Tag 欄位大小（`STS`）。|
|**271:268**|`NPDGL`|**Namespace Preferred Deallocate Granularity Large**：執行 `Dataset Management`（Deallocate）時建議的較大釋放粒度（單位：LBA）。|
|**275:272**|`NPRG`|**Namespace Preferred Read Granularity**：建議的最小讀取粒度（0-based，單位：LBA）。|
|**279:276**|`NPRA`|**Namespace Preferred Read Alignment**：建議的讀取起始位置對齊單位（0-based，單位：LBA）。|
|**283:280**|`NORS`|**Namespace Optimal Read Size**：可達到最佳讀取效能的 I/O 大小（0-based，單位：LBA）。|
|**287:284**|`NPDAL`|**Namespace Preferred Deallocate Alignment Large**：執行 `Dataset Management`（Deallocate）時建議的較大對齊單位（單位：LBA）。|
|**291:288**|`LBAPSS`|**LBA Format Placement Shard Size**：為最大化寫入效能，建議在切換至下一個 Reclaim Group 前，寫入單一 Reclaim Group 的最佳 LBA 數量。|
|**295:292**|`TLBAAG`|**Tracked LBA Allocation Granularity**：`Get LBA Status` 指令回報已分配 LBA 時所使用的對齊與粒度（單位：LBA）。|
|**4095:296**|—|Reserved（保留欄位）。|

---

### 2. CNS = `06h`（CSI = `00h`）：特定指令集的 Controller 資料結構

_(I/O Command Set Specific Identify Controller Data Structure, Figure 120)_

這個結構完全**沒有列出任何 Opcode 支援清單**，而是呈現控制器針對 **NVM 指令集專屬操作**（Verify、Write Zeroes、Write Uncorrectable、Dataset Management 等）的**單筆資料量／範圍上限**，以及規範版本與特定能力旗標：

|Byte 位移|欄位縮寫|欄位名稱與呈現資訊說明|
|:--|:--|:--|
|**00**|`VSL`|**Verify Size Limit**：`Verify` 指令的單筆最大（或建議最大）資料量上限，以 \(2^n \times \text{CAP.MPSMIN}\) 表示。|
|**01**|`WZSL`|**Write Zeroes Size Limit**：`Write Zeroes` 指令的單筆最大（或建議最大）資料量上限，以 \(2^n \times \text{CAP.MPSMIN}\) 表示。|
|**02**|`WUSL`|**Write Uncorrectable Size Limit**：`Write Uncorrectable` 指令的單筆最大（或建議最大）資料量上限，以 \(2^n \times \text{CAP.MPSMIN}\) 表示。|
|**03**|`DMRL`|**Dataset Management Ranges Limit**：`Dataset Management` 指令單次可處理的最大（或建議最大）Range 數量上限。|
|**07:04**|`DMRSL`|**Dataset Management Range Size Limit**：`Dataset Management` 指令單一 Range 內的最大（或建議最大）LBA 數量上限。|
|**15:08**|`DMSL`|**Dataset Management Size Limit**：`Dataset Management` 整筆指令可處理的最大（或建議最大）總 LBA 數量上限。|
|**16**|`KPIOS` _(Bit 0)_|**Key Per I/O Supported**：標示控制器是否支援 Key Per I/O 加密金鑰標籤功能。|
|**17**|`WZDSL`|**Write Zeroes With Deallocate Size Limit**：當 `Write Zeroes` 指令設定 `Deallocate` 位元時，單筆最大（或建議最大）資料量上限（單位：\(2^n \times \text{CAP.MPSMIN}\)）。|
|**19:18**|`AOCS`|**Admin Optional Command Support**：NVM 指令集專屬的可選 Admin 功能支援旗標（Bit 0 為 `RALBAS`，表示是否支援 `Get LBA Status` Action Type `02h` 回報已分配 LBA）。|
|**23:20**|`VER`|**Version**：控制器支援的 NVM Command Set 規範版本描述子（Specification Version Descriptor）。|
|**24**|`LBAMQF`|**LBA Migration Queue Format**：控制器在即時遷移（Live Migration）時支援的 User Data Migration Queue 條目格式（例如 `0h` 代表 Entry Type 0）。|

_(註：若主機查詢的 `CSI` 所對應的 I/O 指令集規範並未定義專屬的 Identify Controller 結構，則呼叫 `CNS = 06h` 時控制器會回傳全 `0` 的 4 KB 資料。)_

---

🔍 如果你想對照 **ZNS（Zoned Namespace, `CSI = 02h`）** 或 **Key Value（`CSI = 01h`）** 等其他指令集在 `CNS 05h/06h` 的結構差異，目前來源尚未包含這些指令集規範；需要的話我可以透過網路搜尋幫你查證並整理對照。