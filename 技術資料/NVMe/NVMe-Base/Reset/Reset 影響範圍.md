在 **NVM Express Base Specification, Revision 2.3** 中，明確指出 **Controller Reset 的影響範圍是所有 Controller Level Reset (CLR) 中最小的子集（subset）**，主要證據集中在 **Section 3.7.2** 與 **Section 3.7.2.1**，以及相關暫存器與指令定義中：

---

### 1. 最直接的總結條文：Section 3.7.2.1 (Controller Reset)

規格書在定義 **Controller Reset**（將 `CC.EN` 從 `'1'` 清為 `'0'`）時，開宗明義指出它是其他 CLR 效果的「子集」：

> _"The effect of a CLR initiated by a Controller Reset is a **subset** of the effect of a CLR initiated by any other method."_  
> （由 Controller Reset 觸發的 CLR，其影響效果是任何其他方式觸發之 CLR 的子集。）

並接著列舉了三項「**不會**被 Controller Reset 改變／重置」的範圍：

1. 不會重置特定 properties（詳見 Section 3.7.2）。
2. 不會改變部分虛擬化（Virtualization）設定值（詳見 Section 5.2.13.3.1 與 5.4.10）。
3. 不會改變部分 Feature 設定值（詳見 Section 5.2.26.1.7）。

---

### 2. 具體影響範圍差異：Section 3.7.2 (Controller Level Reset) & Offset 14h (`CC.EN`)

**Controller Level Reset (CLR)** 是一個總稱，包含四種觸發方式：NVM Subsystem Reset、Controller Reset、Cross-Controller Reset 指令，以及 Transport 層特定重置（如 PCIe FLR 等）。在 Section 3.7.2 與 `CC.EN`（Figure 41）的描述中，明確點出 **「Controller Reset」與「其他 CLR」** 的三個主要範圍落差：

- **Controller Properties 與暫存器的保留（Memory-based 控制器）** 一般 CLR 會重置所有 NVMe controller properties 與內部狀態，但**若是由 Controller Reset 觸發的 CLR**，以下屬性**不會被重置**：
    
    - **Admin Queue 屬性**：`AQA`、`ASQ`、`ACQ`（這三者的定義章節也分別註明：_"This property shall not be reset by a Controller Level Reset initiated by a Controller Reset."_）。
    - **Persistent Memory Region (PMR) 屬性**：`PMRCAP`、`PMRCTL`、`PMRSTS`、`PMREBS`、`PMRSWTP`、`PMRMSCU`、`PMRMSCL`。
    - **Controller Memory Buffer Memory Space Control (`CMBMSC`)**。  
        _(對比：若由 PCIe Function Level Reset 觸發 CLR，僅保留 `CMBMSC`，上述 Admin Queue 與 PMR 屬性皆會重置。)_
- **Transport 層狀態（如 PCIe 暫存器）** Section 3.7.2 明確指出：
    
    > _"For all CLRs **except those initiated by a Controller Reset**, the controller properties defined by the transport (e.g., the PCIe registers defined by the PCIe Base Specification) are reset as defined by the applicable NVMe Transport binding specification..."_  
    > （除了由 Controller Reset 觸發的 CLR 之外，所有其他 CLR 都會重置 Transport 層定義的控制器屬性，例如 PCIe 暫存器。）  
    > 在 `CC.EN`（Figure 41）的欄位說明中也重申，Controller Reset 不會影響 transport specific state（包含 MMIO MSI-X 暫存器）。
    
- **與 Host 的通訊中斷與未完成指令處理** Section 3.7.2 特別加註了一段關鍵差異：
    
    > _"Note that all CLRs **except those initiated by a Controller Reset** result in the controller immediately losing communication with the host. In all these cases, the controller is unable to indicate any aborts or update any completion queue entries."_  
    > （除了 Controller Reset 之外，所有其他的 CLR 都會導致控制器**立即失去與 Host 的通訊**，且無法回報任何 Abort 或更新 CQE。）  
    > 相對地，在執行 Controller Reset 後，Message-based 控制器仍可繼續處理 Fabrics 指令（如 `Property Get`、`Property Set`）。
    

---

### 3. 其他章節對「非 Controller Reset」的額外要求

規格書在其他功能章節中，也刻意將「Controller Reset」排除在較高層級的重置需求之外，間接印證其影響範圍較小：

- **Virtualization Management（Section 5.4.10 / Figure 520）**：在配置 Primary Controller Flexible Allocation（Action `1h`）時，新分配的資源是在「下一次由**非 Controller Reset** 以外的方法觸發之 CLR（_following the next Controller Level Reset initiated by any method other than a Controller Reset_）」後才生效。
- **Configurable Device Personalities（Minimum Required Reset Type）**：在回報變更 Personality 所需的最小重置類型時，規格書甚至專門定義了一個 `02h Limited Controller Level Reset`，明文規定為需要「**非 Controller Reset** 觸發的 Controller Level Reset（_requires a Controller Level Reset other than a Controller Level Reset initiated by a Controller Reset_）」。

🔍 如果你想進一步比對 **PCIe Transport Specification**（例如 PCIe Conventional Reset / Hot Reset / FLR 與這兩者的對應關係），可以把左側來源中的 Transport Spec 勾選起來，我可以幫你查對具體的暫存器重置清單。