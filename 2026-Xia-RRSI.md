---
title: "【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】"
tags: [paper, agents, recursive-self-improvement, regularization, status-inbox]
concepts: ["[[Agent harness]]", "[[Recursive self-improvement]]", "[[Adaptive overfitting]]"]
papers: ["[[【Harness²：Recursive Agent Harnessing for an Open World】]]", "[[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]", "[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]", "[[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]", "[[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]", "[[【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】]]"]
---

# 【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】

| 項目 | 內容 |
|---|---|
| 作者 | Peng Xia、Rujun Han、Zifeng Wang、Yanfei Chen、Yufan Zhuang、Yoonho Lee、Chengsong Huang、Han Yu、Zhongying CuiZhu、Yifei Ming、Huaxiu Yao、Burak Gokturk、Tomas Pfister、Chen-Yu Lee |
| 機構 | Google Cloud AI Research、Stanford University、Washington University in St. Louis、UNC-Chapel Hill；作者註明 Peng Xia 於 Google 學生研究期間完成工作 |
| 年份／版本 | 2026；依 arXiv:2609.24972v3（2026-10-04）全文與附錄 A–F 整理 |
| 連結 | [arXiv](https://arxiv.org/abs/2609.24972) · [v3 PDF](https://arxiv.org/pdf/2609.24972v3) · [v3 HTML](https://arxiv.org/html/2609.24972v3) · [程式碼](https://github.com/google-research/rrsi) · [專案](https://regularized-rsi.com/) |
| 引用（IEEE） | P. Xia et al., “RRSI: Regularized recursive self-improvement of agent harnesses,” 2026, *arXiv:2609.24972*, ver. 3. |
| 類型 | arXiv 預印本；agent 系統方法與跨基準實驗，不是模型權重訓練 |
| 動畫 | [互動動畫](https://papers.poyuanchu.com/2026-xia-rrsi/) |
| 相關度 | 5 / 5：直接對應 agent 工作流程、工具、記憶與自動優化；工業 AI 可借用的是驗證與變更治理，不是把基準分數直接搬成產線成效 |

> [!NOTE]
> <b>一句話：</b>讓 agent 自己改提示、工具與流程時，不只問「這次考得更高嗎」，還要限制每次改多少、留下完整失敗歷史、過濾題庫特化、守住歷史最佳分數附近的底線，並要求新增計算成本有收益，才能留下比較能遷移的機制。

## 1 背景：自我改良也會背考題

### 1.1 改的不是模型腦袋，而是工作制度

**Harness** 是包住固定大型語言模型的整套工作支架，包括系統／任務提示、何時規劃與停止的控制流程、工具介面、記憶與技能檔案，以及長任務的上下文壓縮。相同模型，可能因支架不同而記得讀檔、能從命令失敗恢復，或真正把結果寫進指定檔案。

<b>Recursive self-improvement（RSI，遞迴自我改良）</b>在本文是系統層級：目前 agent 的執行軌跡產生回饋，另一個 proposer（提案模型）據此修改 harness，再執行、評分與選擇。模型權重全程固定，不能把它描述成模型不斷訓練自己。

### 1.2 為什麼只保留最高分不夠？

一般演化回圈是「跑任務 → 看失敗 → 提案 → 在相同任務評估 → 保留高分」。反覆重用有限的 **evolve set（演化集）**，等於每輪都看同一張考卷。即使沒直接寫入答案，也可能逐漸記住評分規則、文件種類或工具環境。

作者區分三個風險：

- **基準特化**：把某套法律工作評分規則寫成常駐指令，換領域後不一定有用。
- **追逐雜訊**：多次隨機執行總有一個偶然高分，反覆挑最大值會把運氣當進步。
- **複雜度累積**：每次多加反思、提示與工具，雖然分數稍升，token 與執行步數卻一直增加。

過去 Meta-Harness、AHE、TTHE、HarnessX 都能自動改支架；本文的差異不是解鎖某個特定元件，而是管理「搜尋過程如何把回饋變成永久改動」。

## 2 核心想法：開放能改什麼，約束怎麼改

RRSI 不把搜尋空間限縮成只改 prompt。提示、流程、配置、上下文、工具、技能、記憶、子代理仍能新增、修改或刪除；正則化作用於提案與選擇兩端。

<center>
<img src="https://arxiv.org/html/2609.24972v3/pipeline.png" alt="RRSI 提案端與選擇端正則化架構" width="95%">
<br>
<b>圖 1：讓開放式支架搜尋經過受約束的轉移規則（原論文 Figure 2）</b>
</center>

> [!NOTE]
> <b>圖 1 怎麼看：</b>左側藍區 A–C 管「怎麼花搜尋能力」：每輪編輯額度退火、保留正負歷史、停滯時探索未用元件。右側綠區 D–G 管「什麼能留下」：洩漏篩檢、雜訊調整底線、成本限制與結構剪枝。中央不是重新訓練模型，而是由現有支架提案，再選最高分的合格候選；沒有合格者就不變。

<b>三種經典正則化只是一種角色類比：</b>限制同時編輯數量像 L0 的基數約束；移除無用結構像 L1／Lasso 的稀疏化；壓抑總資源膨脹像 L2／Ridge 的收縮。本文沒有對異質程式元件求 L1／L2 norm，也沒有最小化帶這些範數的連續 loss。

白話比喻是維護一個工作 SOP：早期可改幾件相關事項找方向，後期一次只驗一件；被證明沒用的提醒不能無限加回；新流程還要通過品質與耗時檢查。

## 3 技術細節

### 3.1 評分與成本的單位

令 agent 為 $A=(\pi,H)$，$\pi$ 是固定模型，$H$ 是支架。對任務 $x$ 的軌跡 $\tau$，驗證器給 $r(x,\tau)\in[0,1]$，成本 $c(\tau)$ 為 policy token。每個任務執行 $k$ 次：

$$
\hat S(H)=\frac{1}{k|\mathcal D_{\mathrm{evolve}}|}\sum_x\sum_{j=1}^{k}r(x,\tau_x^{(j)}),\qquad
\hat C(H)=\frac{1}{k|\mathcal D_{\mathrm{evolve}}|}\sum_x\sum_{j=1}^{k}c(\tau_x^{(j)}).
$$

這是式 (3) 的通用表示；實際 benchmark 指標還包括 criterion-weighted rubric、win rate 與 Medal Score，不能把所有分數都稱為「答對任務比例」。公式以 0–1 分數運算，表格以 0–100 顯示。

### 3.2 提案端：一次改多少、依據什麼改

**退火編輯額度，式 (4)：**

$$
b_t=\left\lceil b_{\min}+(b_{\max}-b_{\min})\frac{1+\cos(\pi t/T)}{2}\right\rceil.
$$

其中 $b_t$ 是一個候選最多可綁在一起的獨立編輯數，不是候選數，也不是整輪最多修改的檔案數。$b_{\min}=1$、$b_{\max}=3$ 或 4；越後期越稀疏，便於歸因。

> [!WARNING]
> <b>退火端點要分清：</b>附錄 D.1 的實際回圈是 $t=0,\ldots,T-1$，但式 (4) 精確到 $b_{\min}$ 是在 $t=T$。例如 coding 的 $T=20,b_{\max}=4$，$b_{19}=2$，$b_{20}=1$；不能直接說這個列印公式保證「最後一個實際回合只改一件」。動畫計算器顯示理論端點並明確標示，不自行把分母改成 $T-1$。

<b>歷史信用分配：</b>每個測過的原子編輯記錄回合、元件類別、假說、diff、$\Delta S$、$\Delta C$ 與是否成為當輪贏家。被拒絕也保留，不把「最近贏的方案」當成全部知識。若一個候選同時改很多件，每件都繼承相同的候選分數，因此不是已經證明每件都有因果貢獻。

<b>結構化探索：</b>若前 $w$ 輪進步不超過雜訊帶 $\delta$，預留候選名額探索尚未測量的元件。九類元件包括 prompt、control_flow、config、output_plumbing、context_mgmt、client_tool、skill、memory、subagent。探索不是加模型訓練熵項，而是改變下一輪提案方向。

<b>剪枝訊號：</b>附錄式 (11)(14) 用近 $n_{\mathrm{prune}}$ 輪某類元件的最大已測得增益 $g_t(\ell)$，將已探索且 $g_t(\ell)\leq0$ 的類別標記為刪除目標。它們交給 proposer 產生後續移除提案；不是立即盲刪每個被拒候選。

### 3.3 選擇端：四道門，不允許互相抵銷

1. **評分前先讀 diff**：critic 拒絕把任務名稱、實體、答案或特定基準邏輯帶進正式支架的改動，也檢查無效機械與元件不符。提案理由可提到任務名稱，不代表正式 diff 可包含它。
2. **歷史最佳分數底線，式 (5)**：$\hat S(H')\geq S^\star-\delta$。$S^\star$ 是已選演化路徑的 running best，不能每輪跟著目前分數下移，否則微小退步會累積。
3. **依增益選成本分支**：先以目前 incumbent 算 $\Delta S=\hat S(H')-\hat S(H_t)$、$\Delta C=[\hat C(H')-\hat C(H_t)]/\hat C(H_t)$。若 $\Delta S>\delta$，須滿足式 (7)：

$$\Delta C\leq\beta_0+\beta_1\Delta S.$$

4. **領域守門與當輪選優**：還要過實例定義的 guard；合格者中選分數最高，沒有合格者就保留 incumbent。低成本不能抵銷跌破穩定底線，也不能抵銷洩漏。

<b>在雜訊帶內不是套同一條直線。</b>若 $\Delta S\leq\delta$，附錄 D.3 式 (17) 改用：

$$w_s\Delta S-w_c\Delta C+w_n\nu_t(H')>0.$$

$\nu$ 只計算首次出現在「已接受編輯」中的不同結構類別：client_tool、skill、memory、subagent；prompt 不拿新穎性紅利。coding 的 $w_s=0$，所以小幅加分本身無效，須靠省成本或新結構信用。

> [!WARNING]
> 附錄 D.3 說三個 $w$ 值列於 Table 5，但 v3 該表僅列到 $\beta_1$，沒有列出 $w_s,w_c,w_n$ 的數值。因此本筆記不捏造完整預設權重，也不把帶內互動示意冒充作者實作。互動頁只完整實算已公開的帶外分支與底線；帶內明確回報「資料不足，需另套式 (17)」。

### 3.4 有來源的算例

coding 的 $\delta=0.017,\beta_0=0.10,\beta_1=44.5$。附錄 E.1 的 7 次額外通過，對 178 trials 是 $7/178$，允許成本增加 $0.10+44.5\times7/178=1.85$，即 **185%**；候選增加 130% 時可通過這一成本門，但仍需過其他門。若只有 1 次額外通過，$1/178<0.017$，必須走式 (17)，**不能**把直線延伸的 35% 當正式可接受界線。

附錄 F Table 8 的 coding R0-B 加 1.69 個百分點、成本 +26.1%，仍被拒；R8-B 即使成本 −13.6%，分數 −2.81 個百分點也被底線拒絕。engineering R2 從 122/244 到 128/244，增益約 2.46 個百分點，token +1.6%，反映可移轉的工作目錄錯誤恢復機制。

## 4 實驗設定

<center><b>表 1：三個演化環境與各自未見的評估（§4.1、附錄 B）</b></center>

| 領域 | 演化集與基礎 harness | 留出／OOD 評估與指標 |
|---|---|---|
| Coding | Terminal-Bench 2.1，89 tasks；Terminus-2；每任務 2 trials | SWE-bench Verified：fail-to-pass 成功且 pass-to-pass 不退步的 resolve rate |
| Agentic workspace | Harvey LAB，固定 120 evolve／40 ID held-out；ReAct、MCP、動態 toolbelt、ReSum 式上下文 | Harvey criterion 通過率；JobBench 加權 rubric；GDPval 對人類專家勝率；APEX-Agents 480 tasks 的 pass@1 |
| Engineering | EngDesign 免專有授權的 61 tasks；每任務 4 trials；模擬器／testbench | Frontier-Eng v1，Medal Score，以固定金銀銅門檻給 1／0.67／0.33 的平均信用 |

**ID** 是與演化環境同分布但不參與搜尋的留出任務；**OOD** 是不同基準、任務、工具或驗證器。共有八個 benchmark，但 Harvey 分成兩個 split，所以主實驗表有九個 split：三個 evolve、一個 ID held-out、五個 OOD。

主要 policy、proposer、analyst、critic 使用 Claude Opus 4.8。coding 另獨立使用 Gemini 3.5 Flash 演化，再把其 harness 不變地移到 Gemini 3.1 Flash Lite；這與「直接把 Claude 演化結果換 Gemini」不是同一個實驗。

<center><b>表 2：重要超參數（原論文 Table 5）</b></center>

| 項目 | Coding | Workspace | Engineering |
|---|---:|---:|---:|
| 回合 $T$／每任務 trials $k$ | 20／2 | 20／2 | 40／4 |
| 雜訊帶 $\delta$ | 0.017 | 0.004 | 0.020 |
| 編輯額度 $b_{\max}\to b_{\min}$ | 4→1 | 3→1 | 4→1 |
| 停滯視窗／探索候選名額 | 3／1 | 3／1 | 3／1 |
| 剪枝視窗 | 4 | 4 | 5 |
| $\beta_0$／$\beta_1$ | 0.10／44.5 | 0.10／35.4 | 0.15／24.4 |

基準對照都從同一 $H_0$ 出發，使用相同固定 policy、evolve set 與候選預算。超參數不使用 held-out／OOD 調整；附錄 E.1 也明講成本容許量參照 opening rounds 校準，因此不是完全無人工設計。

> [!WARNING]
> <b>評估文字的邊界：</b>GDPval 附錄 B.5 同時寫 185 tasks、雙順序評判與每位 judge 204 comparisons，三者無法直接對上；本文不據此推算原始勝負數。Frontier-Eng 文字稱 47 tasks，排除重用的 EngDesign domain 並使無法建環境者不得分，又稱 38/47 contribute credit；本筆記保留作者報告的 Medal Score，不自行重建未公布的逐題分母。

## 5 結果：演化分數較低，遷移反而更好

### 5.1 Workspace 完整比較

<center><b>表 3：同設定對照（原論文 Table 1；0–100 分，越高越好）</b></center>

| 方法 | Harvey evolve | Harvey ID | JobBench | GDPval | APEX |
|---|---:|---:|---:|---:|---:|
| 未演化 $H_0$ | 89.4 | 86.9 | 36.0 | 48.8 | 34.2 |
| Meta-Harness | 93.0 | 89.2 | 37.1 | 49.1 | 35.7 |
| AHE | 90.7 | 88.7 | 37.2 | 47.2 | 33.1 |
| TTHE | 91.1 | 88.5 | 35.2 | 47.0 | 31.7 |
| HarnessX | 91.8 | 89.1 | 36.3 | 48.5 | 34.3 |
| RRSI | 90.5 | 89.2 | 40.7 | 52.3 | 37.9 |

RRSI 在 Harvey evolve 只加 1.1 個百分點，比其他演化方法小；Harvey ID 與 Meta-Harness 同為 89.2，不能稱獨占第一。OOD 的 JobBench／GDPval／APEX 分別加 **4.7／3.5／3.7 個百分點**。三個不同指標的算術平均依作者定義，從 39.7 到 43.6，增加 3.9 分；這不是一個合併任務的成功率。

> [!WARNING]
> <b>摘要最大值不一致：</b>v3 摘要與 introduction 寫五個 OOD「up to 4.3 points」，但同版 §4.2、Table 1、Table 6／7 的 JobBench 明列 36.0→40.7，即 **+4.7**。本筆記採明確表格，不重複摘要的最大值。這是同一版本內的矛盾，沒有進行多版本追查。

### 5.2 正則化與成本的取捨

<center><b>表 4：消融與推論成本（原論文 Table 2）</b></center>

| 版本 | Evolve | ID | OOD 平均 | 百萬 policy tokens／trial |
|---|---:|---:|---:|---:|
| $H_0$ | 89.4 | 86.9 | 39.7 | 1.56 |
| 不加正則化 | 92.8 | 88.9 | 40.3 | 3.80 |
| 拿掉提案約束 | 90.7 | 88.8 | 41.9 | 2.69 |
| 拿掉接受約束 | 91.5 | 88.7 | 41.0 | 3.59 |
| 完整 RRSI | 90.5 | 89.2 | 43.6 | 2.42 |

對照不加正則化，RRSI OOD +3.3 分，tokens 減少 $(3.80-2.42)/3.80=36.3\%$；摘要寫少 30%，與這組列印數值算出的 36.3% 不同；本筆記不推測該摘要數字的計算來源。**對照未演化 $H_0$，tokens 反而增加 55.1%**。所以正確說法是「比無正則化演化省」，不是「比不演化省」，更不是端到端時間快 36.3%；表格沒有包含整個搜尋的所有總成本。

附錄 F Table 9 的 workspace 最終支架只接受 32 個已評估候選中的 4 次改動：一個 coverage/depth re-check，加三個讀回產出檔案、回報缺少內容的標準函式庫 probe。對照 Meta-Harness 累積 730 字常駐方法、TTHE 約 8,500 字協定。這提供「可重用檢查比題庫化提醒更能轉移」的具體案例，不能當成所有領域都該保留恰好四個規則。

### 5.3 跨領域與跨模型

<center><b>表 5：主要跨領域結果（原論文 Table 7 Run 1）</b></center>

| 基準／角色 | $H_0$ | RRSI | 增益 |
|---|---:|---:|---:|
| Terminal-Bench evolve | 74.2 | 80.2 | +6.0 |
| SWE-bench OOD | 82.0 | 83.8 | +1.8 |
| EngDesign evolve | 50.0 | 54.9 | +4.9 |
| Frontier-Eng OOD Medal | 17.7 | 22.0 | +4.3 |

engineering 使用固定模擬器而不是 LLM judge，也看到遷移收益，能減弱「只是討好 judge 文風」的解釋，但不能消除所有環境與搜尋偏差。

Table 3 中 Gemini 3.5 Flash 的 Terminal-Bench 是 64.6→78.7（+14.1），SWE-bench 76.8→79.0（+2.2）。Table 4 將該 harness 換成未參與搜尋的 Gemini 3.1 Flash Lite，Terminal-Bench 11.2→14.6：**+3.4 個百分點，相對 +30.4%**。小模型仍只有 14.6，不能由相對比例推論已接近強模型。

### 5.4 不確定性與不能下的結論

附錄 E.2 Table 6 是作者對相同 tasks 做 10,000 次 **paired task-level bootstrap** 的 percentile 95% CI，不把同任務的多 trials 當獨立樣本。例如 JobBench 的增益區間 [+2.9,+7.4]，SWE-bench [+1.1,+4.0]。這些是作者報告，非本筆記從原始資料重算，也不是對未來新環境的保證。

Table 7 另報兩次獨立搜尋，workspace OOD 平均 43.6／43.7，兩次所有 split 相對 $H_0$ 都增加。這有助分開「評估抽樣變動」和「搜尋路徑變動」，但兩次仍不足以描述長期自我演化的全部不確定性。

## 6 總結

RRSI 的價值不是發現 agent 能改自己的 prompt，而是把自我改良當作需要防過擬合的搜尋問題。提案端控制單次容量、歷史與探索；選擇端用洩漏、歷史最佳底線與成本控制守住永久狀態。表格顯示，較大的 evolve 分數未必帶來較好的 OOD 分數。

> [!TIP]
> <b>可以借用：把 agent 的每次自改當成可回滾的工程變更。</b>一次只引入少量機制，記錄正負結果，以固定資料量度分數與 token，保留從未參與調整的領域作最後驗證。真正值得留下的可能是「讀回產出、檢查缺項、從錯誤恢復」等一般機制，而不是越長越完整的提示。

> [!WARNING]
> 研究不更新模型權重；正則化名稱是類比，不是 norm-penalized 訓練。critic 的拒絕不能證明沒有所有形式的間接洩漏；經過反覆搜尋的 evolve 分數仍不是無偏驗證。未提供的帶內權重、退火端點與評估文字疑點都限制獨立重現。八個基準與兩次搜尋，不等於已驗證無限持續自我改良、安全自治或工業部署。

## 7 我的筆記

### 重點筆記

>

### 可以借用的地方

- **RAG 系統**：把檢索策略、文件切片、引用檢查分成可辨識的變更；不同資料庫保留 OOD 測試，不只在固定問答集上調到最好。
- **工業與工程代理**：候選須同時滿足品質底線與資源上限，不能靠某個目標大幅改善抵銷有效輸出率退步。模擬器的穩定評估能降低 judge 文風偏差，但仍須現場驗證。
- **預測／最佳化管線**：同樣的精神可用於特徵、前處理或求解流程搜尋；這是延伸建議，不是本文實驗。時間序列還需時間切分與避免未來資料洩漏，不能只照搬隨機 task split。
- **技能／記憶管理**：保留失敗假說與來源 diff，定期要求組件證明用途；「寫入 memory」不等於更新模型，也不等於已有可歸因效益。

### 疑問

- 式 (17) 三個權重的完整值為何？如何同時保留結構探索與避免只為新穎而增長？
- 退火實際採用的最後回合索引是否與式 (4) 相同？若改成 $T-1$ 分母，需另列版本，不能當文字修正。
- 若每次基礎模型、工具與資料分布都變，雜訊帶、running best 與信用歷史應如何重新校準？
- 納入 proposer、critic、所有被拒候選與環境成本後，完整演化的投資回收如何？
- 長期部署是否應用真正獨立的最終測試集與人類審批，防止反覆查看 OOD 最後也變成訓練集？

### 相關

- [原論文方法 §3](https://arxiv.org/html/2609.24972v3#S3) · [附錄 D：完整分支](https://arxiv.org/html/2609.24972v3#A4) · [附錄 E：設定與可靠性](https://arxiv.org/html/2609.24972v3#A5) · [附錄 F：支架案例](https://arxiv.org/html/2609.24972v3#A6)

- [[Agent harness]]
- [[Recursive self-improvement]]
- [[Adaptive overfitting]]

<!-- BATCH-RELATED -->
- [【Harness²：Recursive Agent Harnessing for an Open World】](https://hackmd.io/@Yuan1108/rkWQCH4lmx)
- [【Self-Improvement Memory Enables Continual Recursive Self-Improvement】](https://hackmd.io/@Yuan1108/rJ_XAHVlXx)
- [【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】](https://hackmd.io/@Yuan1108/H1gNRSVlQx)
