---
title: Sanitize
spec: NVMe Base Specification 2.0 / 2.1
section: "5.24 (Sanitize Command), 5.16.1.18 (Sanitize Status Log), 8.1.26 (Sanitize Operations)"
opcode: "0x84"
lid: "0x81"
tags:
  - nvme
  - admin-command
  - sanitize
  - security
status: verified
---

# Sanitize

> [!SUMMARY] 一句話定位
> **Sanitize** 是由控制器在**背景執行**的資料徹底清除機制（涵蓋所有 User Data、Cache 與備用區塊），支援 `Block Erase`、`Overwrite`、`Crypto Erase` 三種模式；執行期間需透過 **Sanitize Status Log (`LID 0x81`)** 或 **Asynchronous Event** 追蹤進度與結果。

---

## 1. 核心概念與運作狀態機

### 三種清除模式（Sanitize Action）

| 模式 | `SANACT` | 原理說明 | 適用情境 / 特性 |
| :--- | :---: | :--- | :--- |
| **Block Erase** | `0x02` | 對所有物理 NAND Block 執行底層抹除（Erase） | 清除徹底，一旦抹除即無法恢復 |
| **Overwrite** | `0x03` | 以指定 32-bit Pattern（`CDW11`）重複覆寫現有資料 | 可指定覆寫次數（1~16 次），耗時最長 |
| **Crypto Erase** | `0x04` | 更換或銷毀內部加密金鑰（Media Encryption Key） | 速度最快，原資料因無金鑰而無法解密 |

### Sanitize 狀態機（概覽）

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> InProgress : Sanitize Cmd (Block Erase / Overwrite / Crypto Erase)
    InProgress --> Idle : 成功完成 (發送 Sanitize Completed AE)
    InProgress --> RestrictedProcessing : 執行失敗 (AUSE=0)
    InProgress --> UnrestrictedProcessing : 執行失敗 (AUSE=1)
    RestrictedProcessing --> Idle : Sanitize Cmd (Exit Failure Mode, SANACT=0x1)
    RestrictedProcessing --> InProgress : 重新下發 Sanitize Cmd
    UnrestrictedProcessing --> Idle : Sanitize Cmd (Exit Failure Mode, SANACT=0x1)
```

> 細部狀態轉換請見：[[Sanitize State Machine]]、[[Failure Handling]]、[[Exit Failure Mode]]

---

## 2. 關鍵資料結構與欄位定義

### 2.1 確認支援能力：Identify Controller — `SANICAP`（Bytes `331:328`）

> [!NOTE]
> `SANICAP` 是 Identify Controller Data Structure 中的獨立欄位（Bytes `331:328`），**不屬於** `CTRATT`（Bytes `99:96`）。

| Bits | 欄位名稱 | 說明 |
| :---: | :--- | :--- |
| `31:30` | `NODMMAS` | No-Deallocate Modifies Media After Sanitize（`00b`: 未定義、`01b`: 不會額外修改、`10b`: 會額外修改）。詳見 [[No-Deallocate Modifies Media After Sanitize]] |
| `29` | `NDI` | No-Deallocate Inhibited（`1` 表示不支援 `NDAS=1`）。詳見 [[No-Deallocate Inhibited]] |
| `28:3` | Reserved | 保留 |
| `2` | `OWS` | `1` = 支援 **Overwrite** |
| `1` | `BES` | `1` = 支援 **Block Erase** |
| `0` | `CES` | `1` = 支援 **Crypto Erase** |

### 2.2 命令參數：Sanitize Command（Admin Opcode `0x84`）

#### Command Dword 10 (`CDW10`)

| Bits | 欄位名稱 | 說明 |
| :---: | :--- | :--- |
| `31:11` | Reserved | 保留 |
| `10` | `EMVS` | Enter Media Verification State（NVMe 2.1+）。詳見 [[Enter Media Verification State]] |
| `9` | `NDAS` | No-Deallocate After Sanitize（`1` = 完成後不 Deallocate LBA）。詳見 [[No-Deallocate After Sanitize]] |
| `8` | `OIPBP` | Overwrite Invert Pattern Between Passes（每次覆寫反轉 Pattern） |
| `7:4` | `OWPASS` | Overwrite Pass Count（`1~15` 代表對應次數，`0` 代表 `16` 次） |
| `3` | `AUSE` | Allow Unrestricted Sanitize Exit（失敗時是否允許進入 Unrestricted Mode）。詳見 [[Allow Unrestricted Sanitize Exit]] |
| `2:0` | `SANACT` | `001b`: Exit Failure Mode、`010b`: Block Erase、`011b`: Overwrite、`100b`: Crypto Erase、`101b`: Exit Media Verification State |

#### Command Dword 11 (`CDW11`)

| Bits | 欄位名稱 | 說明 |
| :---: | :--- | :--- |
| `31:0` | `OVRPAT` | Overwrite 模式使用的 32-bit 覆寫資料樣式（非 Overwrite 時忽略） |

### 2.3 進度與狀態查詢：Sanitize Status Log Page（`LID = 0x81`）

| Bytes | 欄位名稱 | Bit 細分與說明 |
| :---: | :--- | :--- |
| `1:0` | `SPROG` | Sanitize Progress（`0` ~ `65535` / `0xFFFF`）。僅在 `SSTAT[2:0] = 010b`（進行中）時為有效進度值；完成後為 `0xFFFF`。進度百分比 = `(SPROG / 65535) × 100%` |
| `3:2` | `SSTAT` | **Bits `2:0`（狀態）**：`000b` 從未執行、`001b` 最近一次成功、`010b` 進行中、`011b` 失敗、`100b` 成功但發生非預期 Deallocation<br>**Bits `7:3`（`OWPASS`）**：Overwrite 已完成的 Pass 次數<br>**Bit `8`（`GDE`）**：Global Data Erased（`1` 表示 Sanitize 後未再寫入資料且未啟用 PMR，詳見 [[Global Data Erased]]）<br>**Bit `9`（`MVCNCLD`）**：Media Verification Canceled（NVMe 2.1+） |
| `7:4` | `SCDW10` | 觸發該次 Sanitize 的 `CDW10` 原始數值 |
| `19:8` | Estimated Time | Overwrite / Block Erase / Crypto Erase 預估時間（秒）；`0xFFFFFFFF` 表示未回報時間，`0` 表示不支援 |
| `31:20` | Estimated Time (No-Deallocate) | 上述三種模式搭配 `NDAS=1` 時的預估時間 |

> 完整 Log Page 說明請見：[[Sanitize Status Log Page]]

---

## 3. 運作流程、邊界條件與衝突處理

### 3.1 Sanitize 啟動時控制器必須執行的動作
1. **清除先前殘留的完成事件**：
   > *"Shall clear any outstanding Sanitize Operation Completed asynchronous event or Sanitize Operation Completed With Unexpected Deallocation asynchronous event."*
   - 若上一次 Sanitize 留有尚未被 Host 取走的非同步事件通知，啟動新 Sanitize 時須先清除；本次完成（成功或失敗）後會再觸發新的 AE。詳見 [[Asynchronous Event]]、[[Asynchronous Event Request]]。
2. **更新狀態日誌**：立即更新 `Sanitize Status Log`（`SSTAT[2:0] = 010b`）。
3. **命令限制**：Sanitize 進行期間會中止或拒絕不被允許的 Admin / I/O 命令（詳見 [[Namespace Sanitize Operation Admin Command Processing Restrictions]]）。
4. **中止背景自檢**：終止正在執行的 [[Device Self-Test]]。
5. **暫停省電轉換**：暫時停用 [[Autonomous Power State Transitions]]（APST），避免執行期間進入低功耗狀態。
6. **釋放 Open Streams**：釋放所有開啟中的 Stream Identifiers（NVMe Directives 的 Streams 功能用於將相近生命週期的資料分組寫入同一 NAND Block，Sanitize 開始時須將其全數釋放）。
7. **異常斷電保護**：若執行途中發生異常掉電（Power Loss），重新上電後控制器會**自動繼續完成** Sanitize（詳見 [[Reset]]）。

### 3.2 控制器必須中止（Abort）Sanitize 命令的情境

| 條件 | 預期回應 Status | 說明 |
| :--- | :--- | :--- |
| 控制器不支援 Sanitize 或指定模式 | `Invalid Field in Command` | 需先透過 `SANICAP` 確認支援度 |
| [[Persistent Memory Region]]（PMR）已啟用 | `Sanitize Prohibited` | PMR 啟用時禁止執行 Sanitize |
| [[Firmware Image Download\|FW Commit]] 等待 Reset 中 | `Firmware Activation Requires ... Reset` / Abort | 若有待 Reset 生效的 FW Activation，禁止執行 Sanitize |
| 另一筆 Sanitize 正在執行中 | `Sanitize In Progress` | 不可重疊執行 |

> [!WARNING] 執行期間的 FW 限制
> 在 Sanitize 運作期間，同樣禁止執行新的 Firmware Activation（即使先前已透過 `FW Download` 下載完成）。

---

## 4. 實戰驗證（`nvme-cli`）

### Step 1：檢查控制器支援的 Sanitize 模式
```bash
nvme id-ctrl /dev/nvme0 | grep sanicap
# 輸出範例：
# sanicap : 0x3  (0b011 -> Bit 0=1 Crypto Erase, Bit 1=1 Block Erase, Bit 2=0 不支援 Overwrite)
```

### Step 2：下發 Block Erase（`SANACT = 0x02`）
```bash
nvme sanitize --sanact=0x02 /dev/nvme0
```
> 指令會立即回傳（背景執行），需輪詢 `sanitize-log` 或等待 AER 確認完成。

### Step 3：輪詢 Sanitize Status Log（`LID = 0x81`）
```bash
nvme sanitize-log /dev/nvme0
```

**實測進度變化紀錄：**

| 階段 | `SPROG` | 計算進度 | `SSTAT` | `SSTAT` 位元解析 |
| :---: | :---: | :---: | :---: | :--- |
| 第 1 次查詢 | `3761` | `5.7%` (`3761 / 65535`) | `0x0002` | `Bits[2:0] = 010b`（進行中） |
| 第 2 次查詢 | `32754` | `49.9%` (`32754 / 65535`) | `0x0002` | `Bits[2:0] = 010b`（進行中） |
| 第 3 次查詢 | `65535` | `100%` (`65535 / 65535`) | `0x0101` | `Bit[8] = 1`（`GDE=1`，資料已清空且未啟用 PMR）+ `Bits[2:0] = 001b`（成功） |

<details>
<summary>展開完整 nvme sanitize-log 實測輸出</summary>

```text
# 第 1 次執行
Sanitize Progress                      (SPROG) :  3761
Sanitize Status                        (SSTAT) :  0x2
Sanitize Command Dword 10 Information (SCDW10) :  0x2
Estimated Time For Overwrite                   :  4294967295 (No time period reported)
Estimated Time For Block Erase                 :  4294967295 (No time period reported)
Estimated Time For Crypto Erase                :  4294967295 (No time period reported)
Estimated Time For Overwrite (No-Deallocate)   :  0
Estimated Time For Block Erase (No-Deallocate) :  0
Estimated Time For Crypto Erase (No-Deallocate):  0

# 第 2 次執行
Sanitize Progress                      (SPROG) :  32754
Sanitize Status                        (SSTAT) :  0x2
Sanitize Command Dword 10 Information (SCDW10) :  0x2
...

# 第 3 次執行（完成）
Sanitize Progress                      (SPROG) :  65535
Sanitize Status                        (SSTAT) :  0x101
Sanitize Command Dword 10 Information (SCDW10) :  0x2
...
```

</details>

---

## 5. 相關筆記連結（MOC）

- **狀態與日誌**：[[Sanitize State Machine]]、[[Sanitize Status Log Page]]、[[Asynchronous Event]]
- **範圍與資料狀態**：[[Sanitization Operation Scope]]、[[Global Data Erased]]、[[Namespace Data Erased]]、[[Additional Media Modification]]
- **No-Deallocate 機制**：[[No-Deallocate After Sanitize]]、[[No-Deallocate Inhibited]]、[[No-Deallocate Modifies Media After Sanitize]]、[[No-Deallocate Response Mode]]
- **失敗處理與限制**：[[Failure Handling]]、[[Allow Unrestricted Sanitize Exit]]、[[Exit Failure Mode]]、[[Enter Media Verification State]]、[[Reset]]、[[Namespace Sanitize Operation Admin Command Processing Restrictions]]
- **關聯功能**：[[Asynchronous Event Request]]、[[Persistent Memory Region]]、[[Firmware Image Download]]、[[Autonomous Power State Transitions]]、[[Device Self-Test]]
