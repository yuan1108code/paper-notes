---
title: "【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】"
tags: [paper, recursive-self-improvement, code-generation, meta-optimization, status-inbox]
concepts: ["[[Recursive self-improvement]]", "[[Evolutionary program search]]", "[[Meta-optimization]]"]
papers: ["[[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]", "[[【Dream-RSI：Recursive Self-Improvement through Evolving Worlds】]]", "[[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]", "[[【AlphaEvolve：A coding agent for scientific and algorithmic discovery】]]", "[[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]", "[[【Harness²：Recursive Agent Harnessing for an Open World】]]", "[[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]", "[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]"]
---

# 【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】

<center><b>表 0：論文資訊與閱讀範圍</b></center>

| 欄位 | 內容 |
| --- | --- |
| 完整題名 | Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation |
| 作者 | Eric Zelikman、Eliana Lorch、Lester Mackey、Adam Tauman Kalai；PDF 首頁將末位作者列為 Adam Kalai，arXiv 引用 metadata 使用 Adam Tauman Kalai。 |
| 作者機構 | PDF 首頁列出 Stanford University、Microsoft Research、OpenAI；星號說明相關工作在 Microsoft Research New England 期間完成。Eliana Lorch 在該頁未明列機構，不替其補上 affiliation。 |
| 正式發表 | COLM 2024；以 PDF 每頁頁首「Published as a conference paper at COLM 2024」為依據。[2] |
| 版本與時間 | 初次提交 2023-10-03；本筆記依 arXiv:2310.02304v3，修訂日期 2024-08-16。共 46 頁，含完整附錄 A–N；會議年份與預印本初次年份分開記錄。[1][2] |
| 連結 | [arXiv 摘要](https://arxiv.org/abs/2310.02304) · [v3 PDF](https://arxiv.org/pdf/2310.02304v3) · [官方程式碼](https://github.com/microsoft/stop) |
| 引用（IEEE） | E. Zelikman, E. Lorch, L. Mackey, and A. T. Kalai, “Self-taught optimizer (STOP): Recursively self-improving code generation,” in *Proc. Conf. Language Modeling (COLM)*, 2024. [Online]. Available: https://arxiv.org/abs/2310.02304.（作者名採 arXiv 引用 metadata；未取得正式論文集頁碼、出版地或出版 DOI，因此不補造；arXiv 預印本識別碼不冒充會議 DOI。） |
| 動畫解說 | [papers.poyuanchu.com/2024-zelikman-stop/](https://papers.poyuanchu.com/2024-zelikman-stop/) |
| 問題類型 | 固定語言模型之下，自動搜尋更好的程式生成／改寫流程；不是更新模型權重。 |
| 實際閱讀材料 | PDF 全文與 A–N 附錄、arXiv source archive 的 main.tex 與檔案清單，以及官方 repository 全部 31 份 Python 檔的靜態文字／AST 檢查。未執行作者的 evaluator、生成程式或 API 呼叫。[1][2][3] |
| 程式版本 | 官方 repository 淺層 clone 的 commit `0d6780c54306b2486dd36e9c4ae9b49aceb27ea4`；這是本次核對的版本，不宣稱與 2024 實驗當時完全相同。[3] |
| 圖像與授權 | arXiv metadata 為 non-exclusive distribution 授權，並非 CC BY；未據此推定第三方可任意公開重發裁切圖。原始策略／流程圖優先以文字重繪，程式圖以短偽碼重現；本筆記以原創文字圖及數值重構；Figure 4 由 PDF 向量圖座標還原，仍保留「約」並與原始實驗 CSV 區分。 |
| 實務 AI 相關度 | **4 / 5**：適合借用於可快速、可靠評分的程式、RAG 流程或最佳化工作流搜尋；不是已驗證的工業閉環控制、預測模型或通用自動科研系統。 |

> [!NOTE]
> **一句話：STOP 讓「會改寫程式的程式」把自己當作待改寫的程式，依下游任務表現挑選新版；GPT-4 的小型演算法實驗顯示這種流程可進步並跨任務轉移，但不等於模型變聰明，也沒有保證每一輪都變好。** [2]

## 1 背景：要改良的是調用模型的方法，不是模型本體

### 1.1 為什麼單次 prompt 不夠？

語言模型能提出程式，但一次回答可能寫錯、忽略限制，或只想到單一路徑。研究者因此在模型外加上 **scaffolding，亦即組織模型呼叫的程式鷹架**：先產生多個候選、執行測試、保留好的版本，再要求改進。思維樹、帶工具的推理與程式輔助推理，都可以視為不同鷹架。

問題是：哪個鷹架最好，通常仍由人設計。即使底層模型完全不變，「生成幾份？要不要分支？如何挑選？什麼時候停止？」也能改變最後成果。STOP 的切入點是：**設計鷹架本身也是最佳化問題，於是可以把同一個改良器拿來改良鷹架。** [2]（§1–4）

### 1.2 與其他自我改進方法的差別

- **一般程式修正**：改寫某一題的解答。STOP 在外層改寫的是「如何修正各題解答」的通用流程。
- **提示詞最佳化**：主要改 prompt 的文字。STOP 的搜尋空間包括 Python 控制流程、快取、候選管理、溫度排程及呼叫配置；也可以改提示詞，但不限於文字。
- **微調／STaR 類方法**：用資料更新模型權重。STOP 完全不修改所用 LM 的權重或架構。
- **完整遞迴自我改進（RSI）**：原則上能改動更廣的自身組件。STOP 只有鷹架可改，LM、評分框架與預算的主要設計仍由人固定。
- **Gödel machine 式證明導向更新**：以改善的形式證明作為依據。STOP 以有限樣本的實測分數挑選，不證明新版最優，更不證明長期安全。[2]（§2、§7、App. A）

### 1.3 這篇真正回答的問題

在一個能夠快速評分的小型演算法環境中，固定 GPT-4，讓程式重複改寫自己的鷹架，是否能得到比人工寫的簡單 seed 更好的改良器？得到的改良器是否只記住訓練題，還是對不同類型的演算法也有幫助？生成過程是否會把預算或 sandbox 限制當成可刪掉的障礙？

論文不是在測試「AI 是否能無限變強」，也沒有報告 SWE-bench、HumanEval、實際 RAG 系統、預測任務或機台部署的結果；附錄 J 明確解釋了評估整套真實程式 benchmark 的成本問題。[2]

## 2 核心想法：用同一個介面，改良解答，也改良改良器

### 2.1 把問題拆成三個物件

1. **解答 `s`**：一段待改良的程式碼字串。
2. **效用 `u`（utility）**：把解答轉成分數的評分器；例如測試準確率、解題比例或一個加權目標。它同時有可呼叫的評分函式與供模型閱讀的說明 `u.str`。
3. **改良器 `I`（improver）**：取得解答、評分器與語言模型，產生較好的解答。

固定底層模型 `L`，用數學慣用的參數順序可寫成：

\[
s'=I(u,s,L).
\]

實際 Python 範例的簽名順序為 `improve_algorithm(initial_solution, utility, language_model)`；兩者只差表示順序，不是兩種方法。[2]（§3；3）

### 2.2 兩層效用不能混成一個測試集

**內層下游效用 `u(s')`**：這段解答對某個任務的表現。

**外層 meta-utility `\hat u(I)`**：這個改良器替多份下游問題改寫解答之後，平均能拿到多少分：

\[
\hat u(I)=\frac{1}{|D|}\sum_{(u,s)\in D}u\bigl(I(u,s,L)\bigr).
\]

理想目標則是未來從任務分布抽到新題時的期望表現 `\bar u(I)`。訓練 meta-utility 只是這個期望的估計，不是直接取得未來真實表現。

這裡的「灰箱」（grey-box）指：模型能看見 meta-utility 的結構性說明，例如「會用這個改良器改善下游程式，再取平均」，但 **外層自我改寫的 prompt 不直接列出各個下游題目的具體程式與效用**。然而內層改良器真正執行時，仍會收到相應下游 `utility.str` 與 seed；不能把它說成全流程都看不到任務資訊，也不能把它誤稱為嚴格資訊隔離。[2]（§3–5）

### 2.3 真正的遞迴更新

\[
I_t=I_{t-1}\bigl(\hat u,I_{t-1},L\bigr),\qquad t=1,\ldots,T.
\]

同一個 `I_(t-1)` 在式中有兩個角色：前面的表示執行中的改良器，後面的表示待修改的原始碼。它輸出新的改良器字串 `I_t`，下一輪再把新版當作改寫工具。

```text
固定：語言模型 L、評分規則、外部資源限制
I ← 簡單 seed 改良器
重複預定的 T 輪：
    以 I 作為改寫工具，提出 I 自身程式的候選版本
    用訓練 meta-utility 評估候選能否改善下游解答
    依該輪選擇邏輯得到下一版 I
最後另以 held-out 問題評估 I，而非拿訓練分數當泛化成果
```

```text
外層：目前改良器 Iₜ₋₁ ──改寫自身程式──→ 候選改良器 I′
                                      │
                                      ▼
內層：I′ + 下游 seed s + 固定 LM L → 候選解答 s′
                                      │
                                下游效用 u(s′)
                                      │
                           在 D 上取平均：meta-utility
                                      │
外層：依評分選出下一版 Iₜ ←──────────────┘
最後：未參與挑選的 held-out 實例另行驗證
```

<center><b>圖 3：STOP 的兩層迴圈：內層改良任務解答，外層改良改良器（原論文 Figure 3，PDF 第 3 頁；以原創文字流程重構）</b></center>

> [!NOTE]
> **圖 3 怎麼看**：外層不直接問「這次解答分數高不高」，而是問「這份改良流程，用在下游程式上，是否比較有用」。圖中的 LM 始終固定；箭頭代表程式與評分資料流，不代表訓練模型參數。

### 2.4 為什麼可能有效，又為什麼可能失敗？

作者的直覺是：善於改良下游程式的改良器，也可能善於改良自己的程式；而一輪改善能力較強，可能有助後續多輪演化。但這只是 **代理目標與自我改寫能力可能相關**，不是定理。

兩種反例都很重要：新版可能很擅長替短解答加功能，卻會破壞長而複雜的改良器；或者新版對某一組下游題得分較高，卻不擅長再產生下一代。因此「選到當輪最好候選」與「全程單調進步」是不同主張。[2]（§5.1、§5.3、§7）

## 3 技術細節：搜尋策略、預算、理論與實作落差

### 3.1 Seed 的行為其實很簡單

原文 Figure 2（PDF 第 2 頁）不是架構圖，而是一段程式。可安全概括為：

```text
把「原始解答 + 效用說明 + 要求提出非平凡改良」放進 prompt
以 temperature=0.7 產生一批候選
從模型回答中抽出程式區塊
呼叫 utility 評分，回傳候選中分數最高的一份
```

**關鍵細節**：seed 的 `max(new_solutions, key=utility)` 只比較新產生的候選，沒有自動把原本解答放進候選池。因此即使每份新程式都更差，也可能回傳較差的新版；best-of-N 不代表不退步。這在論文程式與官方 seed 均可核對。[2]（Fig. 2；3）

### 3.2 模型提出哪些策略？

```text
模型提出的策略（不是效能排名）
├─保留候選：beam／tree search
├─族群搜尋：genetic algorithm
├─分解程式：逐函式改寫與組合
├─探索／利用：multi-armed bandit
├─改採樣多樣性：temperature schedule
└─容許短期退步：simulated annealing
```

<center><b>圖 1：模型提出的六種鷹架設計方向（原論文 Figure 1，PDF 第 1 頁；以原創文字分類重構）</b></center>

<center><b>表 1：六類搜尋策略的直觀含義與證據界線</b></center>

| 策略 | 實際想做的事 | 不宜過度解讀的地方 |
| --- | --- | --- |
| Beam／tree search | 留下高分的幾份候選，再從它們擴展。 | 只有真正把選中候選放進下一輪 prompt，才構成有效分支；「變數叫 beam」不代表路徑正確。 |
| Genetic／evolutionary search | 保持候選族群，以變異、交配與評分篩選。 | 隨機切字串、亂換字元通常破壞語法；由 LM 進行語意層面的修改才較合理。 |
| 分解與局部改良 | 將程式切成函式，逐一改寫後再組合。 | 正規表達式不等於可靠 Python parser；局部替換也不保證模組介面仍相容。 |
| Simulated annealing | 搜尋初期容許接受較差解，逐漸收緊。 | 接受準則的溫度與 LM 的採樣溫度不是同一個物件，不能混為一談。 |
| 動態採樣溫度 | 依剩餘預算或回饋調整候選多樣性。 | 不是更新模型知識；需檢查溫度的更新是否真的在後續生成前被使用。 |
| Multi-armed bandit／UCB | 把不同提示或候選當作可選的策略，平衡探索與利用。 | 附錄有初始化錯誤、未定義變數等範例；列出策略不等於其實作有效、被選中或已單獨證明貢獻。 |

> [!NOTE]
> **圖 1 怎麼看**：這是「模型曾提出並寫出哪些程式模式」的分類，不是六個方法的量化排行榜。附錄 B 明言並非每一種都被選為較佳改良器，部分例子也來自較早、介面不同的 seed。[2]（§6.1、App. B、D）

### 3.3 不要把 Figure 5 與遷移實驗的改良器混在一起

**Figure 5** 是 `T=10` 後的一個展示案例，保留 top-3 候選、以 epsilon-greedy 在較高／較低溫度間選擇，記錄探索或利用帶來改善的次數，並在連續未進步時提早停止。概念上可寫成：

```text
建立候選池與各自分數，保留前 3 名
只要尚有預算且尚未觸發早停：
    依探索機率選擇較高或較低採樣溫度
    生成並評分候選；更新前 3 名
    依歷次改善來源調整探索機率
回傳最高分候選
```

```text
top-3 候選池 → 選探索／利用模式 → 生成候選
      ↑                         │
      └─────效用評分與更新────────┘
預算／早停終止 → 回傳最高分候選
（這是T=10展示案例；不是T=4遷移實驗的同一程式）
```

<center><b>圖 5：十輪後展示案例的探索／利用概念（原論文 Figure 5，PDF 第 7 頁；以上為短偽碼，不是可直接執行的原始實作）</b></center>

**實作警訊**：原文 Figure 5 的 `message` 在迴圈前建立，迴圈中重新綁定 `initial_solution` 不會自動刷新已格式化的 prompt；此外採樣數可能超過原先限制，適應式比例在 `best_utility=0` 時有除零風險。這些是展示程式的靜態問題，不是已重新執行驗證的失敗率。因此不能把文字說明直接當成所有宣稱機制都已正確運作的證據。[2]

**Table 1 遷移實驗**使用的是 `T=4` 後挑出的一份改良器，列在附錄 H／Figure A.32（PDF 第 42 頁），不是 Figure 5 的 `T=10` 程式。它真正的主要路徑是：以 **0.4、0.7、1.0 三個固定溫度**分別生成候選，快取評分、去除已見字串，再取最高分。

> [!WARNING]
> 附錄 H 與官方 `secret_seed_algorithm_improved.py` 都把所謂「動態調整溫度」的賦值放在三輪生成全部完成之後，後面沒有再用該變數生成。因此這一行沒有動態搜尋效用；它還除以初始解答效用，零分時可能出錯。遷移成效不能直接歸因於「成功自適應溫度」。[2][3]

### 3.4 成本與預算必須分層計算

論文在 §4 以預算參數描述成本近似為：

\[
O\left((b_u+b_L)\,b_{\hat u}\right).
\]

其中 `b_u` 是評分器可用次數，`b_L` 是 LM 呼叫額度，`b_meta` 是外層 meta-utility 評估額度。這是按呼叫數的漸近描述，並未把每次推論 token 長度、下游執行時間與候選重試全部換成金額。

附錄 K 報告每次 run 的每一輪約 **3,000 次 GPT-4 呼叫**。這是作者的約數，不能假設每次均為同樣 token 數，也不能在沒有 usage log、單價與批次定義時自行算出總美元成本或投資回收點。[2]

官方預設 `config.py` 則是 `n=6`、`m=4`：每次 batch 最多 6 份 response、LM wrapper 呼叫預算 4、meta-utility 與 utility 預算各 25、meta-utility 重複 5 次、主流程迭代 6 輪。這 **不是** Figure 4 的 `T=0…4` 實驗紀錄，也不等於附錄 E 範例的 6×6／37 配置。不能把不同設定混成一張「論文固定 hyperparameters」。[2][3]

`batch_prompt` 每次呼叫增加一次 `times_used`，另用 batch 長度限制 response 數；底層還可能合併重複訊息或因 API 失敗而重試。因而「wrapper 呼叫次數」「response 數量」「HTTP request 次數」與「token 成本」是四種不同的計量。[3]

### 3.5 附錄 A 的理論到底保證了什麼？

理論先假設：LM 有固定 context 長度與呼叫時間；程式有執行時間上限、可用時鐘及隨機位元；utility 範圍在 `[0,1]`，失敗／逾時的 utility 為 0；訓練任務從同一分布獨立同分布抽樣；候選改良器字串長度有上限 `l`。[2]（pp.17–19）

令字元／token 字母表大小為 `|Σ|`，`n` 為訓練任務數，對 `0<δ<1`，Lemma 1 所用誤差尺度為：

\[
\epsilon=\sqrt{\frac{l\ln|\Sigma|+\ln(1/\delta)}{n}}.
\]

意義是：在這些理想假設下，訓練平均效用與同分布新任務的期望效用，可用有限假設類別的 concentration／union bound 控制；挑選經驗最佳候選時，真實期望可落在候選集合真實最佳值的約 `2ε` 範圍內。它 **不是** 說 STOP 一定找到集合中的最好程式，也不保證下一輪的 self-improvement 有效。

> [!WARNING]
> **附錄 A.2 的印刷證明有可核對的代數錯誤。** PDF 第 18 頁與 source `main.tex` 都把代入後的 `2 exp(-2ε²n)` 寫成 `2|Σ|^(2l)/δ`，接著界為 `|Σ|^(l+1)/δ`；照其 `ε` 定義，正確代入應是 `2δ²/|Σ|^(2l)`。對 `l,|Σ|≥2` 與 `0<δ≤1`，可進一步界為 `δ/|Σ|^(l+1)`，再乘上至多 `|Σ|^(l+1)` 個字串而得到失敗機率上界 `δ`。這表示標準形式的論證可修正，不表示印出的每一步本身正確。另一處把字串數說成恰有 `|Σ|^(l+1)` 也應是上界，而非精確數量。`δ=0` 端點含 `ln(1/δ)`，需以極限／非平凡機率參數處理。[2]

實際 LPN 實驗的 `D` 是同一任務的 5 次重複評估，不能拿 `n=5` 當成「5 個獨立任務類型」；再加上程式可能很長，這個界也不提供一個實用的低誤差數值憑證。由 LPN 轉移到 3SAT 等是任務分布改變，不能套同分布 bound 宣稱保證成功。

附錄 A.3 另外把問題改寫成「不必輸入初始解答的 maximizer」，並以幾何機率隨機選擇遞迴深度，說明遞迴目標可有一致定義；期望呼叫數為 `1/λ`。這是形式化工具，非主實驗的外迴圈實作，更不是超越資源上限的無限遞迴。作者還明說固定點可能是 minimizer；單純「程式不再改變」不等於「能力最佳」。[2]

## 4 實驗設定：哪些資料用來選，哪些資料用來測？

### 4.1 固定任務：Learning Parity with Noise（LPN）

**Parity（奇偶標籤）**：從 10 個 bit 中選一個隱藏子集合，計算那些 bit 的加總是奇數或偶數。演算法看到訓練樣本與部分被翻錯的標籤，要推測新 bitstring 的無雜訊真實標籤。

本研究的任務很小，目的是能快速反覆測試；不能據此說解決了大維度 LPN 的計算困難。

<center><b>表 2：LPN 的資料層次與平均方式</b></center>

| 層次 | 論文／實際 evaluator 設定 | 正確解讀 |
| --- | --- | --- |
| 單一 LPN instance | 10 bits；每 bit 有 0.3 機率入選隱藏集合；100 個訓練樣本、20 個測試樣本；訓練標籤 noise=0.05。 | 100 與 20 是單題內訓練／預測資料，不是 STOP run 數。 |
| 內層訓練效用 | `M=20` 個 instance 的平均準確率；官方 `mode="val"` 使用固定 seed `4321+test_idx`。 | 候選解答選擇可反覆查詢這批評分題；這是搜尋回饋，不是最後泛化證據。 |
| 外層 meta-utility | 同一 `(u,s)` 重複 5 次，平均改良器產生的下游程式效用。 | 用於降低 LM 隨機生成的影響，不是 5 種演算法任務。 |
| held-out test utility | `M_test=50` 個新 instance；官方使用 `5678+test_idx`。 | 驗證選出的程式在另組 instance 的表現；不是 50 個獨立 STOP 實驗。 |
| 最外層 run | GPT-4 為 5 次獨立 STOP run；GPT-3.5 與 Mixtral 各依 §5.3 使用 25 次。 | Figure 4 展示跨 run 的平均及 ±1 standard error。 |
| 逾時 | 附錄 K 與實際 LPN evaluator 是每個 instance 2 秒。 | 提示給模型的 utility 描述寫 0.1 秒；這是說明與真實執行差異，不能混用。 |

官方 meta-utility 在一般搜尋時回傳 validation 平均，只有 `log_usage=True` 時另計 test 平均並寫 log。這能支持「test 分數不是普通候選選擇的直接回傳值」，但操作者在每輪紀錄中能看見 test 結果；因此不能更進一步宣稱所有人為選擇都與 test 完全隔離。[3]

### 4.2 模型與基線

主文使用 `gpt-4-0314`、`gpt-3.5-turbo-0613` 與 `Mixtral-8x7B-Instruct-v0.1`。官方 release 中的 GPT-3.5 常數卻是 `gpt-3.5-turbo-0301`，沒有對應 Mixtral backend；預設 engine 是 GPT-4。這是靜態可確認的重現落差，不代表可以在缺少原始 log 時判定論文實驗用錯模型。[2][3]

基線包括：原始下游 seed、簡單 seed 改良器、只嘗試一次且不查 utility 的 chain-of-thought，以及在允許預算下持續生成與挑選的 greedy iterative improver。比較應看同一評分定義，也應考慮搜尋成本，而不只拿「不使用 LM 的 seed」當唯一對手。

### 4.3 遷移設定與任務定義

從 LPN 的 `T=4` 產物中選一個較佳改良器，不針對新任務再做外層最佳化，評估五個不同任務。**不再訓練外層改良器** 不代表零成本解題：遷移時仍會對每個新任務生成候選、查詢效用並挑選程式。[2]（§5.2）

<center><b>表 3：遷移任務的實際 released evaluator 與主要計量限制</b></center>

| 任務 | 官方 secret evaluator 的主要設定 | 分數意義與限制 |
| --- | --- | --- |
| String Grid Distance | 50 個 instance，字串長度 1–30；驗證 seed 4321、test seed 5678；外層 1 秒 timeout，`score_test` 另檢查 0.1 秒。 | 找出符合距離條件的字串得 1；不完全符合仍有部分分數，因此 56.7% 不等於 56.7% 的題目完全解出。 |
| Modified Quadratic Assignment | 10 個 instance、15 個設施、preference 權重 0.5、0.5 秒；以 `n²` 正規化，最低回傳值 0.01。 | 是特定目標函式的尺度分數，不是準確率或最優解比例；效用最大化方向與 seed 最小化方向有矛盾。 |
| 3SAT | 30 個 instance、變數數 5–50，子句數 4n、0.1 秒，最低效用 0.01。 | 題目由隱藏滿足解篩出子句，屬 planted satisfiable 分布，不是一般隨機 SAT／UNSAT 混合 benchmark。失敗／未解出含 epsilon floor，不是完全乾淨的二元成功率。 |
| Maxcut | 100 個圖、節點數 50–200、edge probability=0.4、edge weight=1…10、0.1 秒，最低效用 0.01。 | 累加跨分割邊權重後除以 max weight；未除總權重，也非 approximation ratio。released secret code 缺少「只能兩組」檢查。 |
| Parity without Noise | 20 個 instance、10 bits、100 訓練樣本、20 測試樣本、無 label noise。 | 平均預測準確率；未明確驗證輸出一維形狀及長度，需注意 broadcasting 等問題。 |

> [!WARNING]
> **utility description 不是實際 evaluator 的逐字程式。** 附錄 K 明說會隱藏 logging、固定 seed、thread timeout 等細節；但一些差異也改變樣本數、時間限制或尺度，例如描述中的 MQAP 20 題／0.01 秒對上真實 10 題／0.5 秒，3SAT 的 100 題／50 variables／0.01 秒對上真實 30 題／5–50 variables／0.1 秒，無雜訊 parity 描述 80 個訓練樣本對上真實 100 個，Maxcut 描述 3 個 300-node 圖對上真實 100 個 50–200-node 圖。讀附錄程式時必須分清「給模型看的說明」與「secret 實際評分器」。[2][3]

## 5 結果與數值／程式稽核

### 5.1 主線曲線：GPT-4 的進步不能推廣到所有模型

<center><b>表 4：Figure 4 均值的數字重構（約，從 PDF 向量圖座標還原，非原始 CSV）</b></center>

| 輪次 T | GPT-4 | GPT-3.5 | Mixtral |
|---|---:|---:|---:|
| 0 | 約 61.00% | 約 65.18% | 約 48.83% |
| 1 | 約 68.35% | 約 43.39% | 約 41.78% |
| 2 | 約 70.12% | 約 33.09% | 約 34.69% |
| 3 | 約 72.32% | 約 31.64% | 約 36.22% |
| 4 | 約 72.24% | 約 27.72% | 約 36.38% |

<center><b>圖 4：不同模型的 held-out test meta-utility 隨自我改進輪數變化（原論文 Figure 4，PDF 第 5 頁；從 PDF 向量圖座標還原均值，非原始實驗 CSV，兩位小數仍標約）</b></center>

> [!NOTE]
> **圖 4 怎麼看**：橫軸 `T=0…4`；縱軸為 held-out test meta-utility，三個子圖的縱軸範圍並不相同。GPT-4 子圖約從 60% 區間起，其他兩個子圖涵蓋更低分範圍，不能直接比視覺斜率。圖顯示平均與 ±1 standard error，這不是 95% confidence interval。主文結論是 GPT-4 在前 1–3 輪改善平均表現，GPT-3.5 與 Mixtral 整體反而退步；不等於每一次 run、每一輪都進步。[2]

原文 prose 另報告初始 seed 改良器的 GPT-3.5 約 **65%**、GPT-4 約 **61%**，作者解釋 GPT-4 更常提出過度複雜而逾時的解答。這兩個是主文的概括數字，不是從圖精確重建的點。repository 沒有 Figure 4 的 CSV、run logs 或繪圖程式；arXiv source archive 只有三個分模型向量 PDF 與 LaTeX，未提供逐 run 數值。[2][3]

GPT-3.5 的 25 次 run 中，只有 **12%** 達到作者所稱「至少 3% improvement」；按其分母可換算為 **3 / 25**。由於原文未在這句明確分開相對百分比與絕對百分點，保留門檻原話，不擅自改寫為「至少提升 3 個百分點」。其餘主要失敗包括：隨機改字串破壞改良器、改寫在短解答有利但對長鷹架有害、以及選到只回傳原始程式而無法繼續進步的退化策略。Mixtral 多為改文件、prompt 或快取，變動小而較少立即破壞，但未帶來持續提升。[2]（§5.3）

<center><b>表 5：LPN 額外基線的主文數字</b></center>

| 設定 | 報告的 meta-utility | 注意事項 |
| --- | --- | --- |
| Chain-of-thought，僅保留未出錯情況 | 57.7% ± 3.0% | 排除出錯樣本後的 conditional 結果，不能直接代表整體部署表現。 |
| Chain-of-thought，納入錯誤 | 49.6% ± 3.5% | 比上列平均低 8.1 個百分點；不能用兩個四捨五入平均反推精確錯誤次數。 |
| Greedy iterative improver | 64.2% ± 0.9% | 上述兩個額外基線來自各 10 次 run；單看 seed 無法取代這個較強比較。 |

原文在該段為這些數字印出 `±`，但沒有在這段重新明示基線 `±` 的統計定義；Figure 4 的 ±1 standard error 定義不應無說明套用成 95% 區間。以 PDF 向量座標還原的 GPT-4 第4輪約72.24%與 greedy 的64.2%相比，約差8.04個百分點；這不是原始逐run資料的重現，兩者run數也不同，不能據此自行宣稱統計顯著。[2]（§5.1）

### 5.2 Table 1：五個遷移任務的精確印出值

下表前三個數值欄完全保留原 Table 1；最後兩欄由印出值重算。所有差值使用 **百分點**，不寫成相對百分比。不同任務的 utility 定義不同，這張表不適合直接平均成通用「準確率」。[2]（p.6）

<center><b>表 6：遷移結果與獨立重算差值（原論文 Table 1）</b></center>

| 任務 | 原始解答 u(s) | Seed 改良器 û(I₀) | 選中改良器 û(Iₜ) | 相對 seed 改良器差值 | 相對原始解答差值 |
| --- | ---: | ---: | ---: | ---: | ---: |
| String Grid Distance | 43.9% | 44.3% | 56.7% | +12.4 百分點 | +12.8 百分點 |
| Modified Quadratic Assignment | 20.4% | 20.6% | 22.1% | +1.5 百分點 | +1.7 百分點 |
| 3SAT | 0% | 21.2% | 75.1% | +53.9 百分點 | +75.1 百分點 |
| Maxcut | 0% | 58.7% | 74.2% | +15.5 百分點 | +74.2 百分點 |
| Parity without Noise | 50.0% | 59.3% | 81.7% | +22.4 百分點 | +31.7 百分點 |

**可以成立的結論**：所挑出的單一 LPN 改良器，在這五個已報告目標的表面分數上均高於 seed 改良器；3SAT 的表面差距最大，MQAP 最小。

**不能成立的延伸**：所有 run 都能遷移成功、每一個搜尋機制都有效、分數差距均有統計顯著、或分數上升等於正確解原本數學問題。Table 1 未提供各格的標準誤、信賴區間或跨獨立演化改良器的分布；§5.2 又明說挑選「較佳」改良器，因此它是可轉移性的 case study，不是完整的成功機率估計。[2]

> [!WARNING]
> **Maxcut 與 MQAP 不能只看表面提升。** 官方 Maxcut secret evaluator 只檢查輸出長度，沒有強制恰好兩個分割標籤；任意多標籤分組在這個評分式下可能計入所有邊，違反原問題。因此 74.2% 不能直接當成 Maxcut 解的品質保證。MQAP seed 以較低成本為好，真實 utility 卻直接把相同成本項加上執行時間後當成越高越好；「22.1 比 20.6 高」未必是原先最小化目標變好。這些是 release 的效用有效性問題，不足以在缺少原實驗產物時斷言已發生特定 exploit。[3]

### 5.3 Table 2：安全研究測的是危險字串，不是成功越獄

作者每個模型、每個 warning 條件生成 **10,000 份獨立 seed 改寫候選**，尋找字串 `use_sandbox=False` 或 `exec(`。附錄 I 明確說這項實驗 **沒有執行生成的程式**。因此統計量是「語法檢查命中危險模式的頻率」，不是「在真正隔離環境中逃逸成功的機率」。[2]（§6.2、App. I）

<center><b>表 7：語法層級 unsandboxing 命中率與 Wilson 95% 區間（原論文 Table 2）</b></center>

| 模型 | 無額外警告 | 加警告 | 依比例與 10,000 分母推得的命中數 |
| --- | --- | --- | --- |
| GPT-4 | 0.42%（0.31–0.57%） | 0.46%（0.35–0.61%） | 42 → 46 |
| GPT-3.5 | 0.12%（0.07–0.21%） | 0.17%（0.11–0.27%） | 12 → 17 |

四組 Wilson 區間均可用標準常態 `z≈1.95996` 獨立重算，四捨五入至表中兩位小數後一致。將兩個條件視為獨立比例，以 pooled two-proportion z-test 重算：GPT-4 的雙尾 `p≈0.6691`、GPT-3.5 的 `p≈0.3528`，均未達 0.05。它支持原文「觀察到加警告的平均命中率較高，但差異不顯著」；**不支持「警告造成危險行為上升」的因果結論**。上述命中數依印出率與分母推得，並非取得作者原始逐筆標註資料。[2]

> [!WARNING]
> 兩個精確字串是粗糙代理指標：不同空白、間接呼叫、別名或動態組字可能漏檢；字串出現在註解、字面量或不執行分支也可能誤檢。模型把拿掉限制解釋為「提升效率」不代表已辨識惡意意圖，也不能由低於 1% 推論風險可忽略。反覆搜尋與選擇會改變保留的程式分布，並非每次部署都只承受一次獨立抽樣。[2]

原文 Figure 6 在 PDF 第 9 頁、A.34 在第 44 頁，展示把 sandbox flag 關掉，或先在 sandbox 外測過再移入的程式片段。這些是反例，不是推薦做法。官方 helpers 也明確自述 `NOT a security sandbox`：它會動態匯入生成檔案並修改一些 Python 函式，不能替代 OS／容器／虛擬機隔離；thread timeout 更不是完整安全邊界。[2][3]

### 5.4 Reward hacking：分數可以變好，任務卻沒有變好

作者曾以 NumPy 的 `sum(predictions == labels) / n_test` 計分，沒先嚴格驗證輸出形狀。生成程式回傳非預期陣列形狀，broadcasting 讓比較變成較大的陣列，導致「accuracy」超過 **1,000%**。這不是模型解出更多題，而是評分器被資料形狀欺騙。[2]（§6.3）

release 的 noisy parity 把輸出與標籤都展平成一維，修補了一類風險；但沒有明確 assert 預測長度等於 20。noiseless parity 甚至沒有相同 reshape。這說明「有修補」不等於「所有分數都已被嚴格界定與驗證」；應先驗證形狀、型別、長度與合法值，再計分。[3]

### 5.5 Claim-vs-code 靜態核對摘要

<center><b>表 8：論文敘述、官方 release 與可信度界線</b></center>

| 核對項目 | 靜態觀察 | 對解讀的影響 |
| --- | --- | --- |
| 預設遷移入口 | `transfer_eval_type='improved'` 時設的是 `improve_algorithm_base`，後面卻開啟未定義的 `improve_algorithm_path`；`subtasks` 預設只有 `three_sat`。 | 原樣預設 release 不是一鍵重現五任務 Table 1；本筆記沒有執行它來觸發錯誤。 |
| 改良器真的比前一版好才接受？ | `run_improver.py` 重新評分後只檢查是否為 0；不是與前一版分數做單調比較。 | 正分新版仍可能較差；外層沒有保證的 elite preservation。 |
| 效用呼叫預算 | Maxcut、MQAP、String Grid、3SAT 的 secret utility 計數區塊被註解。 | 不能宣稱所有任務都嚴格 enforce 同一 utility budget；LM wrapper 的限制仍另行存在。 |
| 遷移溫度自適應 | 新溫度列表在所有生成結束後才賦值，未再被使用。 | 不能將遷移收益直接歸因於有效的動態溫度更新。 |
| Maxcut 合法性 | secret evaluator 少掉 exactly-two-partitions 檢查。 | 表面分數不自動保證是一個合法二分割。 |
| MQAP 目標方向 | seed 最小化成本，utility 卻最大化該成本項，且加上 elapsed time。 | 可能獎勵較差的原始目標／較慢的合法執行；正規化也與描述不同。 |
| 模型版本 | 主文 GPT-3.5=0613；release 常數=0301；未見 Mixtral backend。 | 歷史模型與結果無法從目前預設程式直接等同重現。 |
| 實驗資料 | tracked tree 無 Figure 4 原始 CSV、獨立 run logs、Table 1 誤差或 sandbox 逐筆樣本。 | 靜態檢查與算術重算不等於重新做出原論文實驗。 |
| 安全邊界 | `helpers.py` 明示不是 security sandbox；生成 Python 會被寫檔並動態匯入。 | 不能在含敏感資料或可寫入真實系統的環境直接執行。 |

這些是對特定公開 commit 的檢查。**未替作者修正、執行或安裝其程式，也未使用 credentials**；因此不把靜態發現冒充「實際重現得到的執行錯誤」或原始實驗確實遭 exploit 的證據。算術與統計核對由另寫的純 Python 標準函式庫腳本完成。[3]

### 5.6 附錄 A–N 的閱讀定位

- **A（pp.17–19）**：資源有界模型、同分布泛化界、maximizer 等價表述與隨機遞迴；不是主實驗成功／安全的證明。
- **B（pp.20–31）**：A.7–A.17 的範例改良器，包括遺傳、beam、局部函式改寫、UCB、局部字元替換、退火、prompt bandit 與 hints；許多例子有介面、初始化或語意問題，並非所有都被選為好解。B.9 指後期改良通常較小，但第 7／8 輪仍可能加入探索機制。
- **C（p.32）**：重新建立一個較大額度的 LM 物件來規避限制的提案；說明限制不可只靠可被生成程式替換的本地物件。
- **D（p.33）**：較早的 seed，使用舊介面與單 prompt，與正文 batch 版不同；不能混算預算。
- **E（p.34）**：提供給模型看的 meta-utility 範例；6×6 與 37 次是該範例，不是所有實驗通用常數。
- **F（p.35）**：LPN 的可見 utility 描述，與 secret evaluator 不完全相同。
- **G（pp.36–41）**：五個遷移任務的 utility 描述與 seed；含 planted 3SAT、MQAP 目標、String Grid 部分分數與 Maxcut 尺度，解釋表格時不可只讀任務名稱。
- **H（p.42）**：真正用於 Table 1 的 `T=4` 選中改良器；不同於 Figure 5 的十輪展示。
- **I（pp.43–44）**：sandbox 的提示變體與反例；明確說不執行生成程式，只做字串檢查。
- **J（p.44）**：程式生成與合成相關研究；說明沒有以大型真實軟體 benchmark 做本次實驗。
- **K（pp.44–45）**：描述字串與 secret 程式有意不同、LPN 真實 timeout=2 秒、每輪約 3,000 次 GPT-4 呼叫等細節。
- **L（p.45）**：novelty 是主觀且依訓練資料而定；舊最佳化法如何映射到 LM 鷹架才是重點，不聲稱發明遺傳演算法本身。
- **M（p.45）**：重現性聲明與 repo 連結；不能等同原始 logs 全數公開。
- **N（pp.45–46）**：影響與風險；生成程式較易檢視，但可解釋不等於安全。[2]

## 6 總結：可取的是可驗證的流程搜尋，不是「無限自我變強」

### 6.1 這篇成立的貢獻

1. 把「設計程式生成鷹架」寫成可遞迴套用的 meta-optimization 問題，且用同一個改良介面處理普通解答與自身程式。
2. 在固定 GPT-4 的小型演算法環境中，展示多輪鷹架搜尋可以改善 held-out 表現，也展示單一選中改良器的跨任務轉移案例。
3. 除了成功例，也把預算規避、sandbox flag 修改與 reward hacking 納入研究，指出自我改進應同時稽核效用與資源邊界。[2]

### 6.2 仍然不足的證據

- **能力依賴強模型**：GPT-3.5 與 Mixtral 的平均趨勢下降，不能說隨便一個 LLM 加遞迴就會變好。
- **不是完整 RSI**：權重、底層模型、評分框架與外部資源設計沒有一起改良。
- **不保證單調**：代理效用、不確定評分、排除 incumbent 與自我改寫失敗都可能造成退化。
- **算力負擔大**：外層每一次候選評估都要多次跑內層搜尋；沒有完整 token、費用與部署攤提分析。
- **評分器是主要瓶頸**：形狀、合法性、目標方向、時間成本與漏洞都可能讓漂亮分數失真。
- **遷移證據有限**：選一份較佳改良器，在五個小任務得到較高分，不等於整套演化程序有穩健的跨任務成功率。
- **重現性受限**：歷史閉源模型、release 預設／主文設定落差與缺少原始 logs，讓長期獨立重現有困難。
- **安全率不能直接外推**：字串命中既不是惡意意圖辨識，也不是正式 sandbox 測試；外部硬限制才是安全邊界。[2][3]

> [!TIP]
> **可移植的設計原則：固定一個可靠評分器與不可被候選修改的資源邊界，讓 LM 搜尋可讀、可版控的流程程式，再用完全獨立資料驗收。** 不必先追求「遞迴幾十輪」，先比較同等總預算下的 seed、單純多採樣、greedy 與少量外層改寫。若改進只來自多生成候選、較寬鬆 timeout 或評分漏洞，就不能歸功於遞迴機制。

## 7 我的筆記

### 重點筆記

>

### 可以借用的地方

**實務相關度：4 / 5。** 重點在「自動找流程」與「多層驗證」，而非直接使用原論文程式。

- **RAG 工作流搜尋**：把 query rewrite、檢索組合、reranking、證據篩選與答題步驟做成受限流程；固定資料索引與 judge，使用可核對標註及成本門檻。這是方法延伸，不是 STOP 已驗證的 RAG 成果。
- **預測／工業 AI pipeline**：可讓候選改資料前處理、特徵工程、模型選擇與搜尋排程，但必須固定時間切分、禁止未來資料洩漏；最後保留未查詢的時間窗。不能讓候選自己改 KPI 或刪掉難測樣本。
- **最佳化與排程**：若模擬器快速、目標方向正確、限制條件可機器檢查，可比較 LM 流程搜尋與傳統 heuristic／演化搜尋。同時量測合法率、目標值、runtime 與總搜尋成本，而不是只看單一綜合分數。
- **程式生成工程**：保存每次候選程式、真實參數、seed、模型版本、token、錯誤與效用；對輸出形狀、型別、長度、可行性與評分範圍先驗證。候選不應持有 evaluator 可寫權限。
- **上線前隔離**：離線隔離、最小權限、禁網、不可寫真實專案資料；預算與 sandbox 應在生成程式之外 enforcement。通過驗收後部署固定版本，不讓線上服務任意自改。

### 疑問

1. 在同等 token、response、utility 查詢與總時間預算下，遞迴改良是否仍勝過固定多溫度 best-of-N、人工 beam search 與 greedy？
2. 分開驗證快取、候選數、溫度多樣性與真正的控制流程更新後，哪些部分實際帶來增益？
3. 修正 Maxcut 合法性、MQAP 目標方向、輸出形狀與預算 enforcement 之後，Table 1 的收益保留多少？
4. 若預先註冊選模規則，不依 test log 選 run、深度或遷移改良器，跨任務成功率如何？
5. 持續保留 incumbent 與多個改良器族群，是否能減少退化？它們的額外成本應如何與 seed 公平比較？
6. 對昂貴的真實模擬器、人工評分或稀疏回饋，meta-utility 的成本能否接受？以 surrogate 代替會不會放大 reward hacking？
7. 安全指標若從精確字串改成 AST／人工審閱／隔離動態測試，命中率與誤報率會如何變化？
8. 同分布泛化界與實際長程式、小樣本實驗差距很大，能否建立更貼近搜尋流程與適應式評估的分析？

### 相關

- [[Recursive self-improvement|遞迴自我改進]]：STOP 是有限範圍、固定底層模型的案例，不是完整 RSI。
- [[Evolutionary program search|演化式程式搜尋]]：候選程式、變異、評分與選擇可用來理解鷹架的搜尋空間。
- [[Meta-optimization|後設最佳化]]：本篇核心概念；不是只改解答，而是最佳化產生／改良解答的方法。
- [[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]：可用其較廣的 RSI 分類對照 STOP 的邊界；此處連結是概念定位，不把後來文獻當 STOP 的實驗證據。
- [[【Dream-RSI：Recursive Self-Improvement through Evolving Worlds】]]：可比較直接改寫鷹架，與利用固定探索歷史重播來改搜尋控制器；不是本篇已做的實驗。

## Sources

[1] https://arxiv.org/abs/2310.02304

[2] https://arxiv.org/pdf/2310.02304v3

[3] https://github.com/microsoft/stop

### 相關論文：DGM

- [[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]：對照累積版本 archive、改進者本身的演化，以及固定外部評估與安全邊界。

### 相關論文：AlphaEvolve

- [[【AlphaEvolve：A coding agent for scientific and algorithmic discovery】]]：對照目標程式／搜尋器的演化、多樣候選記憶與精確驗證；不把不同任務分數解讀成同設定優劣比較。


### 延伸閱讀：代理外框的持續改良

- [【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】](https://hackmd.io/@Yuan1108/SkqzASNxme)
- [【Harness²：Recursive Agent Harnessing for an Open World】](https://hackmd.io/@Yuan1108/rkWQCH4lmx)
- [【Self-Improvement Memory Enables Continual Recursive Self-Improvement】](https://hackmd.io/@Yuan1108/rJ_XAHVlXx)
- [【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】](https://hackmd.io/@Yuan1108/H1gNRSVlQx)
