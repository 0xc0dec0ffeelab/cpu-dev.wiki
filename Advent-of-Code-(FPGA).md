# 📦 [Day 12 — Christmas Tree Farm](https://adventofcode.com/2025/day/12)

## FPGA 研究型專案

**模擬驗證 → Tang Primer 25K FPGA 實作**

---

## 🧠 題目摘要（Day 12）

你會收到：

* 6 個標準禮物形狀（多個多格形 polyomino，可旋轉 & 翻轉）
* 一組區域大小（寬 × 高）以及每種形狀的數量
* 需要判斷每個區域是否可以將所有指定形狀的禮物不重疊放進去
* 若能放下全部禮物則該區域算作 1
* 輸出：能放下的區域數量

例如：

```
4x4: 0 0 0 0 2 0
12x5: 1 0 1 0 2 2
12x5: 1 0 1 0 3 2
```

意思是：

* 第一個區域 4×4 需放 2 個 shape 4
* 第二個區域 12×5 需放形狀 0、2、兩個 shape 4、兩個 shape 5
* 第三個區域同樣 12×5 但 shape 4 增加為 3 → 無法放入
  → 結果可放下的 Region 有 2 個。

---

## 🧪 專案流程與目的

你要做的不是直接用 CPU 解題，而是把這個 **區域可否放下多形狀禮物判定問題**，設計成一系列 FPGA 研究階段：

* **階段 A（模擬驗證）**：用 Icarus Verilog + GTKWave 模擬每種硬體設計
* **階段 B（FPGA 實機實作）**：再把各階段成功模擬的 RTL 移植到 Tang Primer 25K 板測試、調整 timing

每階段都要清楚展示：

✔ 改善目標（如 Cycle、Throughput、Resource 使用）
✔ 改善方法（例如平行化、pipeline）
✔ 怎麼觀測（GTKWave 波形、模擬 log、FPGA synthesis report）

---

## 🧠 Day 12 的核心計算需求

雖然這題看起來是 NP-hard（多格形 Exact‑Cover），但如果我們先做 **先驗過濾 / 面積估算判斷** 就能快速判定某些 case 是否能「理論上完全覆蓋區域」；真正做 exact packing 的話是複雜 combinatorial 問題。([[archive.md](https://archive.ph/2025.12.13-004137/https%3A/vmann.net/blog/solutions-aoc-2025/?utm_source=chatgpt.com)][2])

這題對 FPGA 來說不像純 DP 或流水線操作，它更像是一個 **constraint 檢查 / feasibility 判定**。但我們可以拆成：

1. 快速面積條件檢查
2. 搜索 / 組合約束檢查
3. 是否能分割區域以填充所有 shape（可視為 2D bin packing）

後兩者有機會用硬體 search / parallel enumeration。

---

## 🧱 研究型設計階段

---

### ⭐ Stage 0 — 先驗面積可行性檢查（模擬 + FPGA）

📌 **改善目標**
快速過濾完全不可能的 Region（總禮物面積 > 區域面積）

📌 **實作步驟**

1. 解析輸入：額外形狀 section → 計算每種 shape 的面積（每個 `#` 計算數量）
2. 將每個 Region 宽、高以及各形狀數量輸入量化
3. 儲存 RegionArea = Width × Height
4. 計算 PresentsArea = sum(count_i × area(shape_i))
5. 判斷 if PresentsArea ≤ RegionArea

📌 **模擬驗證（Icarus Verilog）**

* 用寄存器存儲形狀面積
* 用加法器累加 PresentsArea
* 用乘法器計算 RegionArea
* 輸出判定位元 (fit / not fit)
* 在 GTKWave 上觀測輸出變化

📌 **FPGA 探索**

* 可用 combinational / pipelined adder tree + comparator
* 可處理多 Region / parallel lane 估算

📌 **觀測方式**

| 觀測項        | 方法                                |
| ---------- | --------------------------------- |
| 正確性        | Compare model vs golden reference |
| Throughput | Cycle/count of Region evaluations |
| Resource   | LUT / FF / BRAM 用量                |

📌 **效果**

快速篩掉 impossible instances
Cycle / region ≈ O(1) per region

---

### ⭐ Stage 1 — 單 Region 詳細組合檢查 (Constraint Enumeration)

📌 **改善目標**
對剩餘需要完整判定的 Region 做 2D packing feasibility search

📌 **實作步驟**

1. 把每個 shape 描述轉為一組可放置 orientation positions（旋轉 + 翻轉後的所有合法位置比對表）
2. 用 constraint solver style approach (`exact cover`) 逐步放形狀
3. 將 2D grid 轉成 bitmask 或 1D 索引序列
4. 在 hardware 模擬不同組合（branch / prune）

📌 **模擬模式**

* 用 bitmask representation
* 每個位置可能放置 shape → 用 LUT lookup 產生 mask
* 用 pipeline 平行列舉組合
* 用 pruning bit checks 排除 conflict placements

📌 **FPGA 探索**

* 多個 search engine pipeline
* 可利用 BRAM 存 shape masks / grid status

📌 **觀測方式**

| 觀測項                       | 方法                               |
| ------------------------- | -------------------------------- |
| Cycle沉                    | 監控 search tree exploration count |
| Parallel speedup          | 多 engine speedup vs baseline     |
| Branch pruning efficiency | Node訪問數觀察                        |

📌 **效果指標**

* 理想情況 search depth ≤ 形狀數量
* 可用 pipeline + parallel reduce nodes

---

### ⭐ Stage 2 — 多 Region Parallel Pipeline

📌 **改善目標**
同時檢測多個 Region → throughput up

📌 **實作步驟**

1. 將 region set 分成多 lane
2. 用 pipeline 串接 shape placement engine
3. 每 cycle 發出 candidate placement判定

📌 **模擬與 FPGA**

* 模擬 pipeline 每 cycle 結果
* FPGA 用 BRAM + pipeline 平行處理多個 Region

📌 **觀測方式**

| 觀測項        | 方法            |
| ---------- | ------------- |
| Throughput | regions/sec   |
| Fmax       | timing report |

---

### ⭐ Stage 3 — 面積 + Constraint 混合檢查（加權 pruning）

📌 **改善目標**
先用總面積估排除，再用 detailed constraint search

📌 **實作步驟**

1. Stage 0 先過濾
2. Stage 1 依次進行詳細 search
3. 限制 search 設定 threshold（area heuristic + conflict pruning）

📌 **效果**

能顯著剪枝 search 空間

---

### ⭐ Stage 4 — 實際板上驗證（Tang Primer 25K）

📌 **可行性**

| Stage   | Tang Primer 25K 實作           |
| ------- | ---------------------------- |
| Stage 0 | ✅ 可實作                        |
| Stage 1 | ⚠ 模擬重，FPGA search engine 需簡化 |
| Stage 2 | ⚠ 少量并行 lanes                 |
| Stage 3 | ✅ Hybrid pipeline            |
| Stage 4 | ✔ 測試報告與資料蒐集                  |

---

## 📊 數據觀測（建議指標）

| 指標                   | Stage 0 | Stage 1                | Stage 2           | Stage 3     |
| -------------------- | ------- | ---------------------- | ----------------- | ----------- |
| Cycle / region       | O(1)    | search space dependent | parallel improved | area‑pruned |
| Throughput           | high    | moderate               | higher            | highest     |
| Resource Utilization | small   | moderate               | larger            | moderate+   |

---

## 🛠 觀測工具與方法

| 工具                | 用途                               |
| ----------------- | -------------------------------- |
| Icarus Verilog    | RTL 模擬邏輯行為                       |
| GTKWave           | waveform 觀察 control/data signals |
| FPGA Synth Report | timing / resource 使用             |
| cycle counter     | 模擬 vs FPGA performance           |

---

## 📌 實驗報告結構（建議）

1. 問題定義與題目抽象
2. 模擬環境搭建（Icarus + GTKWave）
3. Stage0 面積先驗測試
4. Stage1 Constraint search engine
5. Pipeline 平行化實作
6. FPGA 移植與 Performance 觀測
7. 結論與資源提升建議（如更大 FPGA 或 ASIC）

