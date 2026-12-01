這段規格說明的是 **NVMe 控制器組態（`CC`）第 24 位元：`Controller Ready Independent of Media Enable（`CC.CRIME`）**。它的核心作用是讓主機在啟用控制器（將`CC.EN`從`0`設為`1`）的當下，決定控制器要以哪一種**就緒模式（Controller Ready Mode）**完成初始化。

### 1. 兩種 Controller Ready 模式比較

|模式|`CC.CRIME` 設定|`CSTS.RDY` 變為 `1` 時的狀態|適用情境與指令處理限制|
|:--|:-:|:--|:--|
|**Controller Ready With Media**|`0b`|控制器、**所有掛載的 Namespace 及處理 Admin 指令所需的媒體（Media）都已就緒**。|控制器一旦回報 `CSTS.RDY = 1`，即可無誤處理所有 Admin 與 I/O 指令，不允許因媒體或 Namespace 尚未就緒而回傳 `Namespace Not Ready` 或 `Admin Command Media Not Ready`（DNR=0）錯誤。|
|**Controller Ready Independent of Media**|`1b`|控制器本身已就緒，但**掛載的 Namespace 與媒體可能仍在初始化中**（尚未就緒）。|控制器可更快回報 `CSTS.RDY = 1` 並開始處理不存取 Namespace 或媒體的 Admin 指令；在 `CRTO.CRWMT` 時間內，存取 Namespace 的指令或需要存取媒體的 Admin 指令（如 Format NVM、Sanitize、Firmware Commit 等）可能會被暫時中止並回傳 `Namespace Not Ready` 或 `Admin Command Media Not Ready`（DNR=0）。|

### 2. 支援條件與讀寫權限（與 `CAP.CRMS` 連動）

`CC.CRIME` 是否可由主機修改，取決於控制器能力欄位 **`CAP.CRMS`（bits 60:59）**，該欄位包含 `CRIMS`（bit 1）與 `CRWMS`（bit 0）：

- **`CAP.CRMS = 11b`**：控制器同時支援兩種模式，此時 `CC.CRIME` 為**可讀寫（RW）**，主機應在將 `CC.EN` 設為 `1` 之前先寫入 `CC.CRIME` 來選擇模式。
- **`CAP.CRMS = 01b`**：僅支援 Controller Ready With Media 模式（NVMe Base Spec 2.0 及之後版本強制將 `CRWMS` 設為 `1`），此時 `CC.CRIME` 為**唯讀（RO）且固定為 `0`**。
- **`CAP.CRMS = 00b`**：僅見於 2.0 之前的舊版控制器，無法選擇就緒模式，`CC.CRIME` 為唯讀 `0` 且主機應忽略之。

### 3. 對逾時（Timeout）參數的影響

修改 `CC.CRIME` 不會改變 `CRTO`（Controller Ready Timeouts）屬性中的兩個基準值，但會連動改變 **`CAP.TO`** 所回報的數值：

- 當 **`CC.CRIME = 0`** 時，主機應等待 `CSTS.RDY` 轉為 `1` 的最長逾時時間以 **`CRTO.CRWMT`** 為準（`CAP.TO` 亦反映 `CRWMT`，上限 `FFh` 即 127.5 秒）。
- 當 **`CC.CRIME = 1`** 時，`CAP.TO` 會改為反映 **`CRTO.CRIMT`**（上限 `FFh`），代表控制器就緒（`CSTS.RDY = 1`）的最長等待時間；但所有 Namespace 與需存取媒體的 Admin 指令仍最遲須在啟用後的 **`CRTO.CRWMT`** 時間內完成就緒。

📋 如果需要，我可以進一步列出 **Figure 84 中允許回傳 `Admin Command Media Not Ready` 的完整 Admin 指令清單**，或說明在 `CRTO` 逾時發生時的錯誤處理規範。

===========================================================================

這段規格說明的是 **NVMe 控制器組態（`CC`）第 24 位元：`Controller Ready Independent of Media Enable（`CC.CRIME`）**。它的核心作用是讓主機在啟用控制器（將`CC.EN`從`0`設為`1`）的當下，決定控制器要以哪一種**就緒模式（Controller Ready Mode）**完成初始化。

### 1. 兩種 Controller Ready 模式比較

|模式|`CC.CRIME` 設定|`CSTS.RDY` 變為 `1` 時的狀態|適用情境與指令處理限制|
|:--|:-:|:--|:--|
|**Controller Ready With Media**|`0b`|控制器、**所有掛載的 Namespace 及處理 Admin 指令所需的媒體（Media）都已就緒**。|控制器一旦回報 `CSTS.RDY = 1`，即可無誤處理所有 Admin 與 I/O 指令，不允許因媒體或 Namespace 尚未就緒而回傳 `Namespace Not Ready` 或 `Admin Command Media Not Ready`（DNR=0）錯誤。|
|**Controller Ready Independent of Media**|`1b`|控制器本身已就緒，但**掛載的 Namespace 與媒體可能仍在初始化中**（尚未就緒）。|控制器可更快回報 `CSTS.RDY = 1` 並開始處理不存取 Namespace 或媒體的 Admin 指令；在 `CRTO.CRWMT` 時間內，存取 Namespace 的指令或需要存取媒體的 Admin 指令（如 Format NVM、Sanitize、Firmware Commit 等）可能會被暫時中止並回傳 `Namespace Not Ready` 或 `Admin Command Media Not Ready`（DNR=0）。|

### 2. 支援條件與讀寫權限（與 `CAP.CRMS` 連動）

`CC.CRIME` 是否可由主機修改，取決於控制器能力欄位 **`CAP.CRMS`（bits 60:59）**，該欄位包含 `CRIMS`（bit 1）與 `CRWMS`（bit 0）：

- **`CAP.CRMS = 11b`**：控制器同時支援兩種模式，此時 `CC.CRIME` 為**可讀寫（RW）**，主機應在將 `CC.EN` 設為 `1` 之前先寫入 `CC.CRIME` 來選擇模式。
- **`CAP.CRMS = 01b`**：僅支援 Controller Ready With Media 模式（NVMe Base Spec 2.0 及之後版本強制將 `CRWMS` 設為 `1`），此時 `CC.CRIME` 為**唯讀（RO）且固定為 `0`**。
- **`CAP.CRMS = 00b`**：僅見於 2.0 之前的舊版控制器，無法選擇就緒模式，`CC.CRIME` 為唯讀 `0` 且主機應忽略之。

### 3. 對逾時（Timeout）參數的影響

修改 `CC.CRIME` 不會改變 `CRTO`（Controller Ready Timeouts）屬性中的兩個基準值，但會連動改變 **`CAP.TO`** 所回報的數值：

- 當 **`CC.CRIME = 0`** 時，主機應等待 `CSTS.RDY` 轉為 `1` 的最長逾時時間以 **`CRTO.CRWMT`** 為準（`CAP.TO` 亦反映 `CRWMT`，上限 `FFh` 即 127.5 秒）。
- 當 **`CC.CRIME = 1`** 時，`CAP.TO` 會改為反映 **`CRTO.CRIMT`**（上限 `FFh`），代表控制器就緒（`CSTS.RDY = 1`）的最長等待時間；但所有 Namespace 與需存取媒體的 Admin 指令仍最遲須在啟用後的 **`CRTO.CRWMT`** 時間內完成就緒。

📋 如果需要，我可以進一步列出 **Figure 84 中允許回傳 `Admin Command Media Not Ready` 的完整 Admin 指令清單**，或說明在 `CRTO` 逾時發生時的錯誤處理規範。