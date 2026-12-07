---
title: "【Harness²：Recursive Agent Harnessing for an Open World】"
tags: [paper, agent, recursive-self-improvement, harness, status-inbox]
concepts: ["[[Agent harness]]", "[[Recursive self-improvement]]"]
papers: ["[[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]", "[[【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】]]", "[[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]", "[[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]", "[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]", "[[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]"]
---

# 【Harness²：Recursive Agent Harnessing for an Open World】

| 項目 | 內容 |
|---|---|
| 作者 | Ruiyao Xu、Yanfei Chen、Zhongying CuiZhu、Bhavana Dalvi Mishra、Yifei Ming、Han Yu、Rujun Han、Chen-Yu Lee、Tomas Pfister |
| 單位 | Google Cloud AI Research、Northwestern University（依原文作者欄） |
| 年份／版本 | 2026，arXiv:2610.14224v1，2026-10-09 提交；本筆記依 v1，全文含附錄 A–H，共 37 頁 |
| 連結 | [arXiv](https://arxiv.org/abs/2610.14224) · [v1 PDF](https://arxiv.org/pdf/2610.14224v1) · [HTML](https://arxiv.org/html/2610.14224v1) |
| 引用（IEEE） | R. Xu et al., “Harness²: Recursive agent harnessing for an open world,” 2026, *arXiv:2610.14224*. |
| 類型 | 方法與系統實驗；預印本，本文未據此宣稱已通過同儕審查 |
| 動畫 | [互動解說](https://papers.poyuanchu.com/2026-xu-harness2/) |
| 授權 | arXiv 標示 CC BY 4.0；以下原圖保留原論文來源 |
| 相關度 | 5 / 5：可借用到 RAG、文件處理、工業分析代理的流程改良與經驗保存；不是時序預測模型或權重訓練方法 |

> [!NOTE]
> 不只改好這次工作的工具箱，還把「如何診斷、試改、取捨工具箱」留下成為下次的改良經驗；全程不更新基礎模型權重，也不把模型自評當作正確答案。

## 1 背景：模型能力以外，還有執行系統

### 1.1 這篇到底在改善什麼？

Agent harness（代理執行鷹架）是模型外圍的運作系統：系統提示、常駐規則、記憶、可載入技能、工具使用說明、腳本、子代理及工具迴圈插件。相同模型配不同 harness，可能產出完全不同品質的成果。這裡的 harness 不是只換一段 prompt，更不是訓練新模型。

「開放世界」指部署後才到來的新任務，設計 harness 時未必看過。辦公文件、網頁與法律工作經常沒有當場可取得的標準答案；能觀察到的是工具呼叫、執行軌跡（模型怎麼完成工作）及實際交付檔案。把 benchmark 評分器偷偷交給改良器，並不能代表這種部署條件。

### 1.2 既有路線的缺口

- 離線優化：先用固定訓練題與評分器挑 harness，部署後不變；遇到新需求仍可能失效。
- 只記住推理經驗：把舊軌跡濃縮成文字，下次檢索進 prompt；未必能攜帶可執行腳本、技能與工具迴圈控制。
- 只改當前任務：每次重試能變好，但改良經驗沒有累積；也可能把上一題特有的設定直接沿用到下一題。
- 無標準答案時的自評：看起來合理、候選彼此同意，都不等於真的正確。

Harness² 的問題是：能否同時改善這次的執行 harness，以及未來「產生與挑選修改」的能力？遞迴自我改良（recursive self-improvement, RSI）在本文的具體形式，是讓改動經驗持續影響後面的改動，而非宣稱能力會無限自動上升。

## 2 核心想法：兩層遞迴，分開保存

### 2.1 任務層：提出、試跑、選擇性組合

Propose–Probe–Compose 可以白話理解為「提出兩種診斷 → 在相同條件試改 → 看行為證據組合」。一種候選處理跨領域流程（invariant，例如沒開工具、沒驗檔）；另一種處理這個領域的專業規則（domain-specific，例如文件格式、欄位勾稽）。不是請兩個代理各寫一份答案再投票，而是真的修改可執行 harness，再看它們怎麼做事。

### 2.2 改良層：保存操作工具，也保存改良理由

任務結束後，改良器讀取修改差異、試跑、組合決策與採用結果，整理能跨題使用的經驗。資料庫每筆保留完整 harness 與 `EXPERIENCE.md`，不是只留一句「這次成功」。經驗要記適用情境、改哪個元件、觀察到什麼及證據限制；沒有足夠對照可以不新增經驗。

下一題仍從共同的基本 harness 開始，不是繼承上一題整套成品。舊元件由提出候選的階段選擇性複製或改寫；上一題的欄位對應、閾值與事實，都要重新對本題資料核對。

<center>
<img src="https://arxiv.org/html/2610.14224v1/harness2_main_new.png" alt="任務層提出與試跑兩類候選，組合後由經驗反思更新改良資料庫" width="95%">
<br>
<b>圖 1：兩層遞迴的分工（原論文 Figure 3）</b>
</center>

> [!NOTE]
> **圖 1 怎麼看**：左側藍框是當前任務，包含 Initial Harness、Invariant／Domain 兩類候選與 Composer；右側紫框是反思與 Improvement Harness 更新。底部回線代表進入下一題時帶回改良經驗，不代表整個上一題執行 harness 無條件繼承。

## 3 技術細節

### 3.1 兩個狀態與四條更新式

令固定權重模型為 $\mathcal M$，執行 harness 為 $\mathcal H=(c^1,\ldots,c^8)$，當前任務為 $q_t$；$e=(\tau,y)$ 包含軌跡與交付物。$\mathcal E$ 是本題累積的執行與修改紀錄，$\mathcal R_t$ 是引導改良的 harness。原文式 (1)：

$$
(\mathcal H',e',\xi)=\Phi(q_t,\mathcal H,\mathcal E;\mathcal R_t).
$$

$\Phi$ 就是一個提出—試跑—組合步驟；它同時交回新 harness、新執行結果與完整決策紀錄 $\xi$，不是只交一個分數。任務進行中 $\mathcal R_t$ 固定；模型與環境設定也不變。

1. **參考執行**：先用目前 harness 跑題目，取得可檢查的行為，不假設這個答案是對的。
2. **Propose**：根據參考與歷史，分別提通用流程候選與領域候選；可以不改，不能只為了顯得積極而加入規則。
3. **Probe**：同一題、相同模型與環境設定下試跑兩類候選；看改動是否真的對應原來的失誤，以及有無退步。
4. **Compose**：讀取差異與所有可用軌跡，可以合併、修訂、只採一個或維持原 harness；新組合還要實際執行。

### 3.2 八個可修改元件：同一規則放錯地方也有成本

<center><b>表 1：可編輯元件與啟用時機（依原論文 Table 5／附錄 D.3）</b></center>

| 元件 | 何時生效 | 適合承載的內容 |
|---|---|---|
| C1 System prompt | 每次模型呼叫 | 頂層角色、一般操作順序 |
| C2 Guardrails | 每次模型呼叫 | 不可違反的限制與技能觸發條件 |
| C3 Memory | 每次模型呼叫 | 簡短、可持續適用的領域事實 |
| C4 Tool guidance | 每次模型呼叫 | 現有工具何時與如何使用 |
| C5 Subagents | 由 task tool 呼叫 | 獨立上下文的有界調查，回傳精簡答案 |
| C6 Skills | 由 skill tool 按需載入 | 有明確觸發條件的專業多步驟程序 |
| C7 Scripts | 由 shell 執行 | 可確定計算、抽取、轉換與檢查 |
| C8 Plugin | 工具呼叫或回合邊界 | 工具迴圈內強制或提示，不只靠模型記得規則 |

常駐文字每回合都占上下文，技能與腳本則按需啟用。附錄 H 要求每個技能在常駐規則中有明確名稱與觸發句；被技能呼叫的腳本要一起攜帶，不能指到舊資料庫的不存在路徑。編輯器回傳無效樹時重試一次，再失敗就退回開始時的樹並留紀錄（附錄 D.2）。這是執行可用性的檢查，不是答案正確性的 oracle。

### 3.3 平行與循序：寬度不等於深度

平行遞迴先收集 $k$ 次基本執行，再提出 $k$ 個通用流程及 $k$ 個領域候選，每個都試跑。$k$ 個 Composer 分別看到完整候選池 $\mathcal P$ 與參考集合 $\mathcal B$，依原文式 (2)：

$$
\mathcal H'_j=\operatorname{Compose}_j(q_t,\mathcal H,\mathcal B,\mathcal P;\mathcal R_t),\quad j=1,\ldots,k.
$$

各組合再執行一次；實作只做一輪 population update，$k$ 是探索寬度，不是做 $k$ 代演化。依這段流程，不含無效重試與編輯／反思 session，executor rollout 共 $k+2k+k=4k$ 次。

循序遞迴則從 $\mathcal H^{(0)}=\mathcal H_0$ 開始，讓前一輪 harness 與完整歷史進入下一輪。原文式 (3)：

$$
(\mathcal H^{(r)},e^{(r)},\xi^{(r)})=\Phi(q_t,\mathcal H^{(r-1)},\mathcal E^{(r-1)};\mathcal R_t),\quad r=1,\ldots,k.
$$

初始歷史含 $k$ 次基本執行；每輪兩次候選試跑與一次 checkpoint 執行，亦為 $4k$ 次 executor rollout。相同次數不代表相同 token、延遲或錢；循序有前後依賴，平行也受可用併發限制。

當 $k>1$ 時，selector 看匿名交付物、原任務與來源，只能選現有輸出，不能合成新答案，也看不到它來自哪個 harness。$k=1$ 時跳過這個選擇步驟。星號 $\mathcal H_t^\star$ 只表示被採用，不表示已證明最優。

<center>
<img src="https://arxiv.org/html/2610.14224v1/scaling.png" alt="平行候選各自產生，循序候選則沿用前輪結果" width="95%">
<br>
<b>圖 2：平行探索與循序修訂（原論文 Figure 4）</b>
</center>

> [!NOTE]
> **圖 2 怎麼看**：左半 (a) 的 DOM／INV 各列從共同參考出發；右半 (b) 列間黑箭頭表示候選修訂有前後依賴。紫色虛線區只是流程簡圖，具體的每類 $k$ 個候選與 $k$ 個組合，以 §2.2.2 文字為準；不能把左圖讀成只跑 $k$ 份答案的 best-of-$k$。

### 3.4 跨任務更新，不把一次被選上寫成因果

原文式 (4)：

$$
\mathcal R_{t+1}=\operatorname{Update}(\mathcal R_t,\mathcal H_t^\star,\mathcal D_t).
$$

$\mathcal D_t$ 是整個任務的改良紀錄。Reflector 對每個修改元件列 change、observed、verdict；可用 helped、hurt、no observed effect、confounded。多個元件一起改、只有一次試跑等情況，應優先標為 confounded（效果混雜，無法單獨歸因）。附錄 H 最多提取一條可轉移經驗；只剩混雜證據就要縮小主張，甚至 `NO_ENTRY`。保留可執行 harness 不等於每次都新增一條被證實的通用法則。

## 4 實驗設定：改良時不看評分，事後仍要評分

<center><b>表 2：資料、測試範圍與衡量方式（原文 §3.1、附錄 B–D）</b></center>

| Benchmark | 本文測試範圍 | 分數與評估者 |
|---|---|---|
| WorkBuddy-Bench | Code／Web／Office 原始 80／70／50 題；測試 40／35／25 題 | 每題通過檢查比例，含隱藏測試、檔案結構與 LLM／VLM；需要模型評估時用 Gemini 3.5 Flash。Avg. 是三領域等權平均，不是 100 題等權平均 |
| JobBench | 65 題、7 職業領域；31／34 固定切分，報 34 題測試 | Claude Opus 4.8 依加權 rubric 評分，正規化為 benchmark score |
| LAB | 全資料 1,251 題、24 法律領域；本文測 100 題，另 24 題 dev 僅供 Meta-Harness 搜尋 | Claude Sonnet 4.6 判斷逐條 criteria，報 Partial 通過率，不是整題全對率 |

- executor：凍結的 Gemini 3.5 Flash 或 GLM-5，各搭 OpenCode 或 Codex，四種組合。
- editor／selector：預設 Claude Opus 4.8、OpenCode、high reasoning effort。主表不是所有角色都用同一個小模型；同模型實驗另在 Figure 8、$k=2$。
- 基本 harness 是 stock 設定加 benchmark 參考指示；若干常駐檔案起初幾乎是空的，按需目錄起初放元件 placeholder，不能直接等同經過大量人工打磨的 production harness。
- 每個 benchmark／領域 stream 的經驗庫從空開始，依任務順序累積；三次獨立且任務順序打亂的 stream，主表括號是標準差，不是信賴區間。
- 每次 rollout 上限 200 個模型 turns、3,600 秒；WorkBuddy 容器 timeout 為 benchmark 預設的兩倍。#Steps 是 executor session 的模型回合，不含整個改良 pipeline 的所有成本。
- guard 拒絕把含 grader verdict、rubric 或 score 的工作目錄交給改良器。無 ground-truth feedback 是指改良時不用標準答案，不是論文沒有外部評測。

比較方法包括基本 harness、只檢索推理記憶的 ReasoningBank、用訓練題離線搜尋的 Meta-Harness，以及每題獨立修改而不跨題保存狀態的 Harness Scaling。Meta-Harness 的離線準備資源與測試時改良不同，解讀時必須並看其成本邊界。

## 5 結果與錯誤分析

### 5.1 四種組合的主要結果

<center><b>表 3：WorkBuddy 平均分數（原論文 Table 1，均值與標準差）</b></center>

| Executor／初始 harness | Base | Harness² $k=1$ | 單步提升 | 平行 $k=5$ | 相對單步再提升 |
|---|---:|---:|---:|---:|---:|
| Gemini 3.5 Flash／OpenCode | 72.4 (0.9) | 77.5 (2.5) | 5.1 | 80.8 | 3.3 |
| Gemini 3.5 Flash／Codex | 74.5 (1.6) | 77.5 (2.0) | 3.0 | 80.4 | 2.9 |
| GLM-5／OpenCode | 64.2 (1.4) | 75.7 (2.2) | 11.5 | 79.6 | 3.9 |
| GLM-5／Codex | 64.4 (1.2) | 75.3 (1.3) | 10.9 | 78.3 | 3.0 |

$k=5$ 值依原表「單步均值 + Recursion 的均值差」計算；原表未列該設定的標準差，不能沿用 $k=1$ 的括號。主表 WorkBuddy Avg. 與 JobBench Score，四個組合的單步結果均高於比較基準；不代表每個子領域都第一。

<center><b>表 4：JobBench 與 LAB（原論文 Table 2）</b></center>

| Executor／harness | JobBench Base → $k=1$ → $k=5$ | LAB Partial Base → $k=1$ → $k=5$ |
|---|---|---|
| Gemini／OpenCode | 31.5 (1.1) → 36.0 (2.3) → 39.0 | 79.9 (0.6) → 81.9 (0.6) → 84.5 |
| Gemini／Codex | 33.9 (2.6) → 35.3 (3.5) → 39.5 | 71.6 (1.3) → 75.6 (4.5) → 78.5 |
| GLM-5／OpenCode | 20.6 (2.0) → 24.2 (0.9) → 28.4 | 59.6 (2.7) → 71.4 (2.9) → 78.1 |
| GLM-5／Codex | 23.6 (2.3) → 24.8 (0.2) → 27.9 | 58.1 (2.3) → 65.9 (2.7) → 70.7 |

摘要三個最大單步增益可由表格重算：WorkBuddy 的 GLM-5／OpenCode $75.7-64.2=11.5$ 分；JobBench 的 Gemini／OpenCode $36.0-31.5=4.5$ 分；LAB 的 GLM-5／OpenCode $71.4-59.6=11.8$ 個百分點。這三個最大值不是同一個模型在所有資料集上的共同增益。

> [!WARNING]
> 「所有設定比 Base 好」不等於「所有設定超過最強基準」。Gemini／Codex 的 LAB，單步 Harness² 為 75.6%，Meta-Harness 為 76.5%，落後 0.9 個百分點。LAB 的 11.8 是百分點，不是相對提升 11.8%。三次 stream 與標準差不足以單憑表格宣稱統計顯著。

### 5.2 分數與成本要拆開

Gemini／OpenCode 的 WorkBuddy #Steps 從 Base 25.4 變成單步 21.9；GLM-5／OpenCode 則從 13.5 變成 13.7。JobBench 的 Gemini／OpenCode 從 63.6 變成 69.3。好的 harness 不保證更短執行，更不能把單次 executor 回合下降說成整個 pipeline 省成本。

Figure 6 使用最終提交前所有 token 計算比較，包含執行與改良；兩個受測 Harness² 設定在該圖的經驗 Pareto frontier（沒有另一個受測點同時更便宜又更好），不代表任何模型、價目或併發條件下都最划算。平行執行可能降低等待時間，但不會取消額外計算。

### 5.3 哪些部分有用？

<center><b>表 5：機制消融（原論文 Table 3，Gemini／OpenCode，$k=1$）</b></center>

| 設定 | WorkBuddy | JobBench | 相對完整方法下降 |
|---|---:|---:|---|
| 完整 Harness² | 77.5 | 36.0 | — |
| 不讀寫 library | 74.4 | 34.2 | 3.1／1.8 分 |
| 兩名泛用 editor，取消 INV／DOM 分工 | 74.6 | 32.3 | 2.9／3.7 分 |
| 只從候選選一個，取消 composition | 75.9 | 34.1 | 1.6／1.9 分 |

同樣兩個候選、相同 probing 預算下，明確分工仍有幫助；不是單靠多叫一個模型。附錄 Table 6 另外在已改善的 $k=5$ harness 移除元件，不重做優化：完整 WorkBuddy Avg. 80.8，拿掉 skills、scripts、prompt-group 後為 75.5、77.1、79.3。這是保留元件的貢獻測試，不能把各下降相加當成獨立因果分解。

### 5.4 經驗會轉移，但要注意測試時間方向

§4 Figure 7 的直接修改實驗：不給參考執行、候選試跑與資料庫時，Code 從 73.4 掉到 63.2，Web 從 69.9 掉到 65.0；顯示「直接請模型改規則」可能有害。累積更豐富探索的 library 可幫助後續修改，JobBench 經驗庫也能幫助 WorkBuddy。

附錄 E.2 的 leave-one-out 把「自己那題」從已完成資料庫拿掉後重跑，WorkBuddy 77.5 → 79.4、JobBench 36.0 → 37.7。但它能讀到原先時間軸上較晚任務的經驗，因此是離線重用分析；不能當作線上未來任務增益。再次執行本身也可能影響差異。

### 5.5 工具可靠度與失敗模式

<center><b>表 6：工具呼叫與錯誤率（原論文 Table 7，Gemini／OpenCode，$k=1$）</b></center>

| 測試 | 平均工具呼叫 Base → Harness² | 工具錯誤率 Base → Harness² |
|---|---|---|
| WorkBuddy | 20.0 → 17.8 | 0.8% → 0.5% |
| JobBench | 27.4 → 32.8 | 14.4% → 9.1% |
| LAB | 20.8 → 25.2 | 2.0% → 1.6% |

JobBench 錯誤率少 5.3 個百分點，相對減少約 36.8%；這不是少呼叫工具，因為平均呼叫反而增加。更可靠地使用工具與更少使用工具是兩件事。

附錄 E.6 的九個退步案例分成選錯候選、錯誤前提在候選間擴散，以及執行／評分變異等問題。WB-code 曾選到事後 55 分輸出，而不是 95 分輸出；LAB 某例覆蓋變窄，54 掉到 26。這些分數只在事後分析可見，不是 selector 當時的輸入。

> [!WARNING]
> Probe 檢查的是「改動伴隨什麼行為」，不是驗證真理。所有候選可能共用相同錯誤前提；一次試跑也不能隔離隨機性與多元件修改的效果。沒有 verifier 時尤其不能因多數同意或被選上就把事實寫入永久記憶。

原文 Figure 9 的 JobBench 案例，流程錯誤是未跨檔勾稽、未重新開啟產物驗證；通用 guardrail 與領域 skill／工具說明聯合處理後，事後分數 43.1 → 77.8。它支持把可執行驗證與專業規則拆開設計，但單一案例不是平均因果效果。

## 6 總結：學的是改良方法，不是改寫權重

Harness² 的貢獻在於把當前 harness 的可執行試改，與跨任務累積的改良經驗連起來。它用通用／領域雙候選增加診斷視角，用行為對照支持選擇性組合，用 library 保存可重用元件和證據。下一題仍回到共同起點，避免上一題特殊狀態無條件污染後面。

限制同樣具體：額外 rollout 和 editor session 要花錢；自評與行為對照有偏誤；測試預算只在有限範圍掃描；資料庫日漸變大時的淘汰、去重、過期與檢索仍是未來方向。原文沒有證明無限自我改良、普遍正確性或跨所有部署環境的穩定收益。

> [!TIP]
> 可以借用的不是「每題都開 20 次模型」，而是把每個修改寫成可回溯單位：觀察哪個失誤、改哪個元件、用什麼同條件試跑、有什麼副作用、哪些事實只適用本題、何時應該不留下通用經驗。

## 7 我的筆記

### 重點筆記
>

### 可以借用的地方

- **文件／工業分析代理**：把跨檔資料勾稽寫成領域 skill，把檔案重開、欄位與總數檢查交給 script；不要用更長 prompt 代替確定計算。
- **RAG 系統**：區分檢索／引用的工作流程失誤與領域知識不足；保存來源約束與引用檢查程序，不能把上一次檢索片段當永久事實。
- **優化與預測流程**：可優化資料前處理、實驗紀錄與報表驗證 harness，但預測準確率仍須時間切分／獨立測試；模型自評不能代替預測誤差。
- **最小驗證實驗（研究構想，非原文結果）**：挑固定文件任務，保留 baseline、兩類候選與組合的檔案差異和執行結果；先驗證技能觸發、腳本存在、來源欄位一致與輸出可開啟，再用不提供給 editor 的保留評分檢查實際收益及退步。

### 疑問

- 經驗庫擴張後，如何隔離過期規則與資料污染，什麼情況要撤回舊經驗？
- 如何以同一成本上限比較更多 basic rollout、單次修改與雙候選組合？
- 如何設計能挑戰候選共用前提的 probe，而不是再做一次同樣偏誤？
- 哪些工作有可用的機械驗證，哪些只能保留有界不確定性？

### 相關

- [[Agent harness|代理執行鷹架]]：模型周邊的可編輯運作系統。
- [[Recursive self-improvement|遞迴自我改良]]：持續改動也會影響之後的改良。
- [Darwin Gödel Machine 筆記](https://hackmd.io/@Yuan1108/Sk8C80Qk7e)：以 benchmark 評估的代理程式演化；本文則強調無 ground-truth 的部署任務流。
- [STOP 筆記](https://hackmd.io/@Yuan1108/ByZlAhQJXg)：遞迴改寫程式改良器；兩者不能因為都叫 RSI 就視為同一更新機制。


<!-- BATCH-RELATED -->
- [【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】](https://hackmd.io/@Yuan1108/SkqzASNxme)
- [【Self-Improvement Memory Enables Continual Recursive Self-Improvement】](https://hackmd.io/@Yuan1108/rJ_XAHVlXx)
- [【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】](https://hackmd.io/@Yuan1108/H1gNRSVlQx)
