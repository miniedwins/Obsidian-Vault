

If a namespace sanitize operation has been performed on every namespace that exists in the NVM subsystem and no user data has been written to any of those namespaces since each namespace sanitize operation completed successfully, then the Global Data Erased bit (refer to Figure 302) in the Sanitize Status log page for the sanitization target of the NVM subsystem shall not be set ‘1’ as a result of successfully completing those namespace sanitize operations

### 1. 核心邏輯：範圍（Scope）的差異

NVMe 的 Sanitize 指令分為兩種層級：

- **Subsystem-wide Sanitize (全子系統)：** 針對整顆硬碟，包含所有 Namespace、快取 (Cache)、以及**未分配的空間 (Unallocated space)**。
    
- **Namespace Sanitize (單一命名空間)：** 只針對特定的 Namespace。
    

這段規範的意思是：

> 「就算你把硬碟裡**每一個**現有的 Namespace 都各別跑了一次 Sanitize，這個 **Global Data Erased** 位元依然**不會**變為 `1`。」


### 2. 為什麼「全做完了」卻不能設為 1？

這涉及到資安上的「最高標準」。Global Data Erased (GDE) 位元一旦設為 `1`，代表的是**整顆實體硬碟（Subsystem）**從頭到腳都是乾淨的。

**個別執行 Namespace Sanitize 無法達到「Global」等級的原因：**

1. **快取資料 (Cache)：** 個別 Namespace 清理可能不會強制清空全域的控制器快取。
    
2. **未分配空間 (Unallocated Space)：** 硬碟裡可能存在尚未分配給任何 Namespace 的空間（例如 Over-provisioning 預留空間）。Namespace Sanitize 碰不到這些地方，但這些地方可能殘留舊資料。
    
3. **共享資源：** NVM Subsystem 可能包含多個 Namespace 共享的元數據 (Metadata) 或內部緩衝區。

### 3. 這個規範對你有什麼影響？

如果你是開發者或資安稽核員：

- **檢查狀態時：** 如果你的目的是確認「整顆硬碟都乾淨了」，你必須檢查 Sanitize Status Log 的 **GDE 位元**。但要讓這個位元變成 `1`，你必須發送 **NVM Subsystem 層級** 的 Sanitize 指令。
    
- **個別操作無效：** 你不能透過循環執行 `Sanitize Namespace 1`, `Sanitize Namespace 2`... 來獲得 GDE 認證。

===========================================================================

對照這份 NVMe 規格表（Figure 229: Persistent Event Log Page），這段定義的實際數值與位元組（Byte）對應關係如下：

  

- **為什麼要「+ 20」：** 從表格最開頭的 Byte `00`（`Log Page Identifier`）一路算到 Byte `19:18`（`Log Header Length` 欄位本身結束），索引 `0` 到 `19` 剛好佔用 **20 bytes**。
    
- **「緊接在後的標頭資訊（that follows）」長度：** 從 Byte `20`（`Timestamp`）開始，往下經過序號、型號、SUBNQN、RCI，直到第三張圖的 Byte `511:480`（`Supported Events Bitmap`）為止，才算整個 Header 結束；這一段的長度為 $511 - 20 + 1 = \mathbf{492\text{ bytes}}$（十六進位為 `01ECh`），這就是 `Log Header Length` 欄位裡實際存放的數值。
    
- **標頭總長度驗證：** 將欄位裡的 `492` 加上前面的 `20`，總和正好是 **512 bytes**（即 Byte `00` 到 `511`），而緊接在後的 Byte `512` 就是第一筆事件紀錄 `Persistent Event 0` 的起始位置。
    

在寫 NVMe 驅動程式或解析 Log 工具時，這個設計是為了保留未來版本的擴充彈性：即使未來的 `Log Revision` 在 Header 尾端新增欄位（使 Header 超過 512 bytes），程式只要讀取 Byte `19:18` 的數值並加上 `20`，就能直接算出 `Persistent Event 0` 的準確起始位址，而不用把 `512` 寫死。

**「總紀錄長度（Total Log Length, TLL）」**（位於 Bytes `15:08`，共 8 bytes）是指這份 Persistent Event Log Page 目前可用的**資料總位元組（byte）數，且計算時有把前面的 Header（標頭）包含在內**。

  

對照整份規格表的結構與實務讀取邏輯，這個欄位的運作方式如下：

- **長度組成公式：**
    
    $$\text{TLL} = \text{Header 長度（512 bytes）} + \text{所有事件紀錄（Event 0 至 Event N）的總 bytes 數}$$
    
- **決定資料結尾位置：** 由於 Byte 索引從 `0` 開始計算，整份 Log 最後一個 Byte 的位置就是 `TLL - 1`。規格表最底部的 `Persistent Event N` 範圍標示為 `(TLL-1):(TLL-K)`（其中 `K` 為該筆事件的長度），就是用 `TLL` 來界定整份資料的終點。
    
- **無事件時的數值：** 當 SSD 內尚未記錄任何事件（Bytes `07:04` 的 `TNEV` 為 `0`）時，`TLL` 的數值就會等於 Header 本身的長度（在 Log Revision `03h` 下即為 `512`）。
    
- **實務讀取流程（Get Log Page）：** Host 端在發送 `Get Log Page` 指令（Log Page ID `0Dh`）建立 Reporting Context 時，通常會先讀取前 512 bytes 的 Header；拿到 `TLL` 後，就能算出後面還有 `TLL - 512` bytes 的事件資料需要抓取，藉此配置正確的 buffer 大小並分批讀完所有 Event。

假設未來某個新版本（例如 `Log Revision` 更新為 `04h`）在 Header 尾端新增了 16 bytes 的欄位，使整個 Header 總長度變成 **528 bytes**，程式在解析與發送指令時的計算方式如下：

  

### 1. 計算 Header 總長度與 `Persistent Event 0` 起始位址

- **讀取欄位：** 從回傳資料的 Bytes `19:18`（2 bytes, Little-Endian）讀出 `Log Header Length` 的值。此時 SSD 韌體會填入 **`508`**（`0x01FC`，即 $528 - 20$）。
    
- **套用公式：**
    
    $$\text{Header 總長度} = 508 + 20 = 528\text{ bytes}$$
    
- **事件起點：** Header 佔用 Byte `0` 到 `527`，因此第一筆事件 `Persistent Event 0` 固定從 **Byte `528`** 開始（取代舊版的 `512`）。
    

### 2. 計算所有 Event 紀錄的總長度

- **讀取欄位：** 從 Bytes `15:08`（8 bytes, Little-Endian）讀出 `TLL`（Total Log Length），假設此時為 **`1024 bytes`**。
    
- **扣除動態 Header 長度：**
    
    $$\text{Event 區塊總長度} = \text{TLL} - \text{Header 總長度} = 1024 - 528 = 496\text{ bytes}$$
    
- 所有事件資料即落在 **Byte `528` 到 `1023`** 的區間內。
    

### 3. 實務發送 `Get Log Page` 時的 Offset 處理

在實際寫程式時，第一步建立 Reporting Context 通常會先抓前 **512 bytes**（足以涵蓋前 20 bytes 的長度資訊）。當解析出 `header_len = 528` 與 `TLL = 1024` 後，第二次發送 `Get Log Page`（Action = Read Log Data）有兩種處理方式：

- **方式 A：直接從事件起點抓取（忽略新版 Header 擴充欄位）** 將 `Get Log Page` 的 **Log Page Offset (LPO)** 直接設為算出的 `528`，抓取長度設為 `1024 - 528 = 496 bytes`。這樣抓回來的 Buffer 第 `0` 個 byte 就直接是 `Persistent Event 0`。（NVMe 規定 LPO 必須是 4-byte / DWORD 對齊，而 Header 欄位設計也皆為 DWORD 對齊，因此 `header_len` 可直接當作 Offset 使用）。
    
- **方式 B：從 `512` 接續抓完並保留完整結構** 將 LPO 設為 `512`，抓取長度設為 `1024 - 512 = 512 bytes`。在這段新抓回的 Buffer 中，前 `16 bytes`（`528 - 512`）屬於新版 Header 的擴充欄位，索引 **`16`** 開始才是 `Persistent Event 0`；若將兩次抓到的 Buffer 串接成完整的 `1024 bytes`，事件起點就依然是索引 **`528`**。
    

Python

```python
import struct

# 假設 buf 已包含完整 log 資料 (或至少前 20 bytes)
tll = struct.unpack_from("<Q", buf, 8)[0]             # Bytes 15:08
log_header_len = struct.unpack_from("<H", buf, 18)[0] # Bytes 19:18

header_total_len = log_header_len + 20  # 508 + 20 = 528
event_0_offset = header_total_len       # 528
events_bytes_len = tll - header_total_len # 1024 - 528 = 496
```



假設前方的 Log Header 總長度為 **512 bytes**（佔用 Byte `0` ~ `511`），因此第一筆事件 **`Persistent Event 0` 的起始 Offset 為 `512`**。

  

# Event Header Length (EHL) , Event Length (EL)

我們從記憶體位置 `512` 開始讀取 `Persistent Event 0`，假設讀到的欄位數值如下：

  

- **Byte `00`（絕對位址 `512`）**：`Event Type` = `02h`（Firmware Commit）
    
- **Byte `01`（絕對位址 `513`）**：`Event Type Revision` = `01h`
    
- **Byte `02`（絕對位址 `514`）**：**`EHL` = `21`**（`0x15`）
    
- **Bytes `21:20`（絕對位址 `533:532`）**：**`VSIL` = `8`**（`0x0008`，假設廠商附帶 8 bytes 私有資訊）
    
- **Bytes `23:22`（絕對位址 `535:534`）**：**`EL` = `24`**（`0x0018`，包含 8 bytes 私有資訊 + 16 bytes 事件資料）
    

### 逐步計算過程

1. **計算 Event Header 總長度**
    
    $$\text{Event Header 總長度} = \text{EHL} + 3 = 21 + 3 = \mathbf{24\text{ bytes}}$$
    
    這 24 bytes 佔用相對偏移 `0` ~ `23`（絕對位址 `512` ~ `535`）。
    
2. **計算 Event Length (`EL`) 內部的資料區間** `EL` 記錄了緊接在 Event Header 後方的總長度（`24 bytes`），扣除 `VSIL`（`8 bytes`）後，實際的 `Event Data` 長度為 $24 - 8 = \mathbf{16\text{ bytes}}$：
    
    - **Vendor Specific Information 起點**：$\text{EHL} + 3 = 24$（絕對位址 $512 + 24 = \mathbf{536}$），長度 `8 bytes`，結束於相對偏移 `31`（絕對位址 `543`）。
        
    - **Event Data 起點**：$\text{EHL} + 3 + \text{VSIL} = 21 + 3 + 8 = 32$（絕對位址 $512 + 32 = \mathbf{544}$），長度 `16 bytes`，結束於相對偏移 `47`（絕對位址 `559`）。
        
3. **計算整筆 Event 總長度與下一筆 Event Offset**
    
    - **整筆 `Persistent Event 0` 總長度**：
        
        $$\text{Event Header 總長度} + \text{EL} = 24 + 24 = \mathbf{48\text{ bytes}}$$
        
    - **下一筆（`Persistent Event 1`）起始 Offset**：
        
        $$\text{當前 Event 起始 Offset} + \text{整筆 Event 總長度} = 512 + 48 = \mathbf{560}$$
        

### 記憶體位址對照表

|**區塊名稱**|**規格公式**|**計算結果（長度）**|**相對 Offset**|**Log Buffer 絕對位址**|
|---|---|---|---|---|
|**Persistent Event Header**|$\text{EHL} + 3$|$21 + 3 = \mathbf{24\text{ bytes}}$|`0` ~ `23`|`512` ~ `535`|
|**Vendor Specific Info**|$\text{VSIL}$|$\mathbf{8\text{ bytes}}$|`24` ~ `31`|`536` ~ `543`|
|**Event Data**|$\text{EL} - \text{VSIL}$|$24 - 8 = \mathbf{16\text{ bytes}}$|`32` ~ `47`|`544` ~ `559`|
|**整筆 Event 0 合計**|$\text{EHL} + 3 + \text{EL}$|$21 + 3 + 24 = \mathbf{48\text{ bytes}}$|`0` ~ `47`|`512` ~ `559`|
|**下一筆 Event 1 起點**|$\text{Offset}_0 + \text{總長度}$|$512 + 48 = \mathbf{560}$|—|**`560`**|

如果該筆事件沒有廠商私有資訊（`VSIL = 0`），`Vendor Specific Info` 區塊會直接省略（長度為 0），`Event Data` 就會緊接在 Event Header 之後，直接從相對偏移 `24`（絕對位址 `536`）開始。



完全正確。只要 `VSIL` 不為 `0`（代表韌體有填入 Vendor Specific Information），解析程式就必須依照規格定義的 Offset 分別定位這兩個區塊；若直接從 `EHL + 3` 讀取 `Event Data`，會把前 `VSIL` 個 bytes 的廠商私有資料誤判為標準事件結構的開頭，導致該筆事件的欄位解析全部錯位。

  

對照規格表中的 Byte 區間，兩者的精確讀取範圍與長度計算如下：

  

- **Vendor Specific Information**（區間 `(EHL+2+VSIL) : (EHL+3)`）
    
    - **起始 Offset：** `EHL + 3`（緊接在 Event Header 之後）
        
    - **結束 Offset：** `EHL + 2 + VSIL`
        
    - **區塊長度：** `(EHL + 2 + VSIL) - (EHL + 3) + 1 = VSIL` bytes
        
- **Event Data**（區間 `(EHL+EL+2) : (EHL+3+VSIL)`）
    
    - **起始 Offset：** `EHL + 3 + VSIL`（必須向後推移 `VSIL` bytes）
        
    - **結束 Offset：** `EHL + EL + 2`
        
    - **區塊長度：** `(EHL + EL + 2) - (EHL + 3 + VSIL) + 1 = EL - VSIL` bytes
        

在實作解析或韌體驗證腳本時，建議加入一項邊界檢查：`EL` 必須大於或等於 `VSIL`。若韌體在特定事件中將所有資料都放進 Vendor Specific Information 而不附帶標準 `Event Data`，則會出現 `EL` 等於 `VSIL`、`Event Data` 長度為 `0` 的合法情況；若 `EL` 小於 `VSIL`，則代表韌體填入的長度欄位有誤。


嚴格來說，`Vendor Specific Information` 是放在 **Event Header 之後、Event Data 之前**的獨立區塊，而不是包含在 `Event Data` 內部；但若從 `EL`（Event Length）所涵蓋的整段後續資料來看，它確實位在整段 Payload 的最前面，緊接著才是標準的 `Event Data`。

  

單筆 Persistent Event 在記憶體中由前到後的完整排列順序如下：

  

1. **Persistent Event Log Event Header**（Bytes `0` ~ `EHL + 2`）：事件標頭資訊（包含 `Event Type`、`EHL`、`VSIL`、`EL` 等）。
    
2. **Vendor Specific Information**（Bytes `EHL + 3` ~ `EHL + 2 + VSIL`）：廠商私有資訊（若 `VSIL = 0` 則直接省略、不佔空間）。
    
3. **Persistent Event Log Event Data**（Bytes `EHL + 3 + VSIL` ~ `EHL + EL + 2`）：標準事件內容（依 `Event Type` 對應 Section 5.16.1.14.1 的各類事件格式）。
    

NVMe 規格將 `Vendor Specific Information` 獨立抽出來放在 `Event Data` **前面**，是為了讓 Section 5.16.1.14.1 定義的各種標準事件結構（例如 `02h` Firmware Commit、`04h` Power-on or Reset）永遠都能從各自區塊的 Byte `0` 開始對齊。解析程式只要先依據 `VSIL` 跳過廠商私有區塊，就能直接用同一套標準結構解析後方的 `Event Data`，不會受到廠商私有資料長度變動的影響。