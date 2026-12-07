---
title: "【Self-Improvement Memory Enables Continual Recursive Self-Improvement】"
tags: [paper, AI-agent, recursive-self-improvement, SIM, CRSI, status-inbox]
concepts: ["[[Agent harness]]", "[[Self-Improvement Memory]]", "[[Continual Recursive Self-Improvement]]"]
papers: ["[[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]", "[[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]", "[[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]", "[[【Harness²：Recursive Agent Harnessing for an Open World】]]", "[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]", "[[【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】]]"]
---

# 【Self-Improvement Memory Enables Continual Recursive Self-Improvement】

<center><b>資訊表</b></center>

| 項目 | 內容 |
|---|---|
| 名稱 | Self-Improvement Memory Enables Continual Recursive Self-Improvement（SIM／CRSI） |
| 作者 | Xin Yu、Fei Xia、Jiaqi Pan、Youbao Tang、Chengzhi Liu、Adams Yu、Sicong Jiang、Yanfei Chen、Lingzhou Xue、Ting Yu |
| 單位 | Google Cloud AI、Google DeepMind、Google Cloud AI Research、The Pennsylvania State University；作者單位依原文列示 |
| 年份／類型 | 2026，arXiv 預印本；未將預印本當成已接受會議論文 |
| 閱讀版本 | arXiv:2611.18856v2，2026-11-29 修訂；本文與附錄 A–F |
| 連結 | [arXiv](https://arxiv.org/abs/2611.18856) · [v2 HTML](https://arxiv.org/html/2611.18856v2) · [v2 PDF](https://arxiv.org/pdf/2611.18856v2) |
| 引用（IEEE） | X. Yu et al., “Self-improvement memory enables continual recursive self-improvement,” 2026, *arXiv:2611.18856*. |
| 動畫 | [互動動畫](https://papers.poyuanchu.com/2026-yu-sim-crsi/) |
| 研究問題 | 換資料集或底層模型後，如何繼續改良同一個 agent harness，而不是只繼承程式、忘記改動的原因？ |
| 相關度 | 5 / 5：直接對應應用 AI、工具型代理、RAG 流程與工業系統的版本升級及實驗紀錄；不直接等於時間序列預測模型的新架構 |

> [!NOTE]
> <b>一句話：不要只把「改好的程式」交給下一輪，也要交接「為什麼改、預期修好什麼、實測成功或失敗、當時用哪個模型和資料」。</b>SIM 是給改良代理外框的工程師代理看的記憶，不是替解題模型更新權重，也不是讓任務代理直接檢索答案的 RAG。

## 1 背景：外框能進步，不代表換環境後仍然合用

一個 LLM agent 不只有語言模型。<b>Harness（代理外框）</b>是圍住模型的可執行系統，包括提示詞、工具介面、上下文管理、解析器、終止條件與執行流程。相同模型只要換外框，就可能更可靠；模型權重完全可以不動。

<b>Recursive Self-Improvement（RSI，遞迴自我改進）</b>在本文指：先執行任務，從軌跡與錯誤找問題，由 proposer（提案者）提出程式修改，再經 selector（篩選與選擇者）挑選下一輪保留的外框。這不表示已發生無限制、自我加速的通用智慧提升。

過往流程通常在固定模型和評測環境中搜尋。現實卻會換資料、升級模型或用一套外框服務多個模型。來源外框中的特殊修補可能變成負擔：例如針對某模型輸出錯誤的 JSON 修復規則，不一定適合另一模型；某資料集的化學式正規化規則，在一般文字分類中可能根本不會觸發。

只繼承程式碼會失去設計脈絡。看到「完成前一定再執行一次檢查」，下一個工程師不知道它是在防沒有執行、漏交檔案，還是解雖可行但不夠好。刪掉可能回歸，原封不動留下也可能卡住。

<b>Continual Recursive Self-Improvement（CRSI，持續式遞迴自我改進）</b>把這個問題明確化：在可執行介面仍相容的前提下，接續既有外框的最佳化。跨資料集時固定 policy（真正解題的模型）；跨模型時固定 benchmark（任務評測）與切分。本文不測任意工具介面重寫後的無條件遷移。

## 2 核心想法：以問題串起改動，不只留下最新版本

SIM（Self-Improvement Memory，自我改進記憶）把紀錄依**根因假說**分組。根因不是已證明的真實因果，而是工程師對反覆失敗的診斷，例如「沒有執行證據就宣告完成」。同一診斷可以累積多次不同修補。

每次嘗試保存四種資訊：

1. **做了什麼及理由**：修改哪個機制，為什麼預期有效。
2. **事先預測**：明確列出預期修好的任務，不能事後才挑成功案例。
3. **觀測結果**：實際修好哪些、哪些沒修好，以及成功／總評估次數。
4. **來源脈絡**：領域、資料集、policy 模型、輪次等 provenance（出處）。

Proposer 與 selector 都讀 SIM。本文實作把**完整記憶放進提示上下文，不做檢索或截斷**；不能把它描述成向量資料庫 top-k RAG。當模型或資料變更，改良代理可以保留原本理由，卻修改、替換或移除原本程式。歷史不因最新版本改寫而消失。

<center>
<img src="https://arxiv.org/html/2611.18856v2/overview.svg" alt="SIM 在外框最佳化外迴圈中的位置" width="100%" style="background:#fff">
<br>
<b>圖 1：SIM 記住改進過程，供提案與選擇使用（原論文 Figure 1）</b>
</center>

> [!NOTE]
> <b>圖 1 怎麼看：</b>上排由左到右是 evolve 任務、評估器、提案者、候選外框及選擇者。灰藍實線是任務、回饋與下一輪保留外框的流動；下方灰色 History 是一般程式、log 與 diff 歷史。青綠框是 SIM，青綠虛線表示 proposer／selector 讀取記憶，青綠實線則把被選中的修改與結果寫回。SIM 不在解題 policy 的權重內，也沒有讓 held-out 答案流回最佳化。

## 3 技術細節：記憶寫入與選擇不是同一件事

### 3.1 外框搜尋迴圈

令 $H_t$ 為第 $t$ 輪外框，$F_t$ 為目前任務回饋，$\mathcal D_t$ 為一般搜尋歷史，$\mathcal C_t$ 為候選集合，$F_t^{\mathcal C}$ 為通過初篩且實際執行的候選回饋。原式 (1) 不使用 SIM；原式 (3) 加入記憶：

$$
\mathcal C_t=P(H_t,F_t,\mathcal D_t;\mathcal M_t),\qquad
H_{t+1}=\mathcal S(H_t,F_t,\mathcal C_t,F_t^{\mathcal C};\mathcal M_t).
$$

$P$ 是提案程序，$\mathcal S$ 是選擇程序；不是梯度下降公式。Selector 在執行前會初篩，並在已評估候選中考量表現、複雜度、領域專屬程度與回歸風險。<b>不是把每個候選都執行，也不是看到最高分就一定接受。</b>

### 3.2 記憶結構與更新規則

原式 (2)：

$$
m_i=\big(c_i,[(a_{ij},o_{ij},p_{ij})]_j\big).
$$

$c_i$ 是根因假說；$a_{ij}$ 包括修改及理由；$o_{ij}$ 包括預測與觀測的任務結果；$p_{ij}$ 為領域、benchmark、policy 與輪次等出處。$j$ 保留嘗試的先後順序。

- 每個提案指向既有根因，或提出新根因。是否語意相符由 proposer 決定，**沒有另訓一個相似度模型**。
- 相同根因文字會確定性合併，但不丟掉舊 attempts。
- <b>只有本輪被 selector 選中的候選寫入 SIM。</b>被選中不代表它的每個預測都成功；即使退步或未修好預測任務，也保留量測結果。
- 如果沒有接受修改，$H_{t+1}=H_t$，$\mathcal M_{t+1}=\mathcal M_t$。其他候選可能仍出現在一般搜尋歷史，但不因此成為 SIM attempt。
- 來源記憶帶到目標後，Full SIM 仍持續追加；Problem-Only 始終只給根因；Harness Transfer 不會在目標階段突然獲得 Full SIM。

附錄 D.3 的 JSON 以 problem 的 `id, name, opened_round, attempts` 為主；attempt 含 `round, sample, accepted, backfilled, what, files, predicted, fixed, missed, passed, total, domain`。`accepted` 指該輪被選中，不是證明任務修復成功；`passed/total` 是 evolve 評估，不是 held-out 成績。不同輪對同任務的預測是不同觀測，不可去重後當成新任務總數。

### 3.3 一個重要反例：可行不等於最優

附錄 F.2 追蹤兩個不同條目：

<center><b>表 1：完成檢查的來源理由與目標修訂（原文 Appendix F.2、Figures 8–9）</b></center>

| 條目 | P5：來源完成控制 | P8：目標解品質 |
|---|---|---|
| 診斷 | 未真正執行或執行失敗便停止 | 約束通過，但解可能只是可行、不是夠好 |
| 起始 | TB2.1／來源 r6 | TB4／目標 r2 |
| 被選中的嘗試 | 3 次 | 2 次 |
| 預測修復實現 | 4 / 6 次任務預測 | 0 / 4 次任務預測 |
| 最終意義 | 需要執行證據的完成閘門 | 阻止明示不可行，對次佳解保留品質提醒 |

P5 來源案例中，git 網站設定任務曾以錯誤帳號測試成功，就宣告完成，外部 SSH 驗證仍失敗。加入跨回合執行檢查後，該任務成功 rollout 從 1/5 到 5/5。但這只是該來源案例，不是整套系統的成功率。

P8 則嘗試提醒代理不能在第一個可行的波導路由就停下。r2 和 r4 都被接受，但兩個預測任務都沒修好。r4 曾加入一次阻擋，後來又修改；最終不是「保證最優解」的硬性閘門。

> [!WARNING]
> <b>不能把 P8 當成已修好最佳化問題的成功例。</b>它展示「失敗的被選中嘗試仍值得保留」，而不是證明某個品質檢查帶來了總分增益。P5 與 P8 在原紀錄是兩個條目，沒有明確父子／refinement 連結。

附錄 F.4 的 P3 是同一條目追加的例子：外部 schema／API 契約不符，來源 r4 修好 1/4 個預測，目標 r5 修好 0/2、r6 修好 1/2。這些是共 8 次任務預測中的 2 次實現，不等於 8 個互異任務或因果效果量。

## 4 實驗設定：先把相同起點與不同預算拆開

### 4.1 四種對照

<center><b>表 2：目標最佳化的起點與記憶（原文 Figure 5／Appendix C.3）</b></center>

| 條件 | 起始外框 | 目標階段可讀的 SIM |
|---|---|---|
| Cold Start | 原始種子 $H_0$ | 無 |
| Harness Transfer | 來源改好的同一 $H_S$ | 無 |
| Problem-Only Memory | 同一 $H_S$ | 只保留根因 |
| Full SIM | 同一 $H_S$ | 完整來源紀錄，並追加目標嘗試 |

三種 transfer 條件的起點相同，這是測記憶最直接的控制；Cold Start 起點不同，不能只比較「增分」來判斷方法好壞。所有條件都保留一般目標搜尋歷史，無 SIM 不代表沒有任何當輪回饋或 log。

### 4.2 模型、資料與切分

主要比較的 proposer 和 selector 都是 Gemini 3.8 Flash。跨資料集時 policy 也固定為 Gemini 3.8 Flash；跨模型時先用 Claude Opus 5.5 跑來源，再用 Gemini 3.8 Flash 繼續**相同 benchmark 與相同 split**。Policy 權重凍結；這不是用 SIM 訓練出一個新 LLM。

<center><b>表 3：來源與目標評估規模（原文 Table 4；每任務 5 rollouts）</b></center>

| 領域 | 來源 → 目標 | 來源 evolve／held-out 任務 | 目標 evolve／held-out 任務 | 分數 |
|---|---|---|---|---|
| Coding | TB2.1 → TB4 | 44／45 | 33／33 | pass@1 |
| 文字分類 | 3 資料集 → 8 個未見資料集 | 206／206 | 500／500 | 逐範例 pooled accuracy |
| Workspace | Harvey LAB → JobBench、GDPval、APEX | 80／80 | 382／383 | 三個 benchmark 各自計分後等權平均 |
| 工程設計 | EngDesign → Frontier-Eng | 34／33 | 24／23 | 來源 pass rate；目標 medal score |

分類來源含 LawBench、Symptom2Disease 的 Gretel adaptation、USPTO-50k；目標含 AG News、GoEmotions、Banking77、Financial PhraseBank、SciCite、TweetEval-Hate、Amazon5、SciTail。分類先把所有範例 pooled，每例同權，不是每資料集同權。Workspace 卻是三個 benchmark 同權，不隨其任務數加權。兩者不能混用。

切分是均勻隨機、約半數、不分層。Only evolve：只有 evolve 分數和軌跡可用來提案、選擇、更新記憶與停止；held-out 只供報告。Infrastructure failure 留在分母並記零。工程目標中與來源重疊的 7 子問題保留在分母，但給零分，以避免重疊收益。

每個來源／目標 run **10 輪、每輪 5 個候選提案**；候選數不等於全數執行，每任務 5 rollouts 又是另一種預算。本文匹配輪數、候選與評估配置，**不保證 token、實際時間或總成本相同**。附錄 C.1 的 coding 每輪約 4 小時是作者報告，不是本筆記的實測。

### 4.3 分數定義與統計單位

Coding 原式 (4)：$\widehat{\mathrm{pass@1}}=\frac{100}{5n}\sum_{i=1}^{n}\sum_{r=1}^{5}y_{ir}$；$y_{ir}$ 是一次 rollout 是否過測。這是在估計單次成功率，**不是 5 次中任一次成功就算過的 pass@5**。

Workspace 原式 (6)：$S_{\mathrm{workspace}}=\frac13\sum_{b\in\mathcal B}S_b$，每個子 benchmark 先轉為 0–100。工程 medal 用 gold = 1.00、silver = 0.67、bronze = 0.33，再按原評測規則彙總；不能把 medal score 直接讀成成功任務百分比。

主要十個設定各條件只有一個完整最佳化 run。每任務 5 rollouts 衡量執行波動，不等於 5 次獨立最佳化。另有 coding 的 10 個獨立來源 run，才支援跨 run 的 paired 比較。

## 5 結果：完整歷史有幫助，但不是每次、每種遷移都贏

### 5.1 跨資料集：六個設定

<center><b>表 4：held-out 目標最終分數（原文 Table 5；每條件一個 RSI run）</b></center>

| 領域／種子 | Cold Start | Harness Transfer | Problem-Only | Full SIM | SIM − Harness |
|---|---:|---:|---:|---:|---:|
| Coding／AHE | 19.39 | 20.61 | 18.79 | 24.85 | +4.24 |
| Coding／Terminus-2 | 19.39 | 19.39 | 20.61 | 21.82 | +2.43 |
| 分類／NoMemory | 72.00 | 71.00 | 73.40 | 73.60 | +2.60 |
| 分類／FewShotAll | 75.92 | 74.12 | 75.52 | 77.92 | +3.80 |
| Workspace／ReAct | 82.98 | 85.07 | 85.54 | 87.89 | +2.82 |
| 工程／ReAct | 40.87 | 42.61 | 42.61 | 46.96 | +4.35 |

六個設定 Full SIM 最高；相對 Harness 高 2.43–4.35 分。Problem-Only 不一定有用：AHE 是 18.79，低於 Harness 的 20.61；只記問題名稱可能不夠。這是描述性結果，不是六個獨立顯著性檢定。

FewShotAll 特別能說明起點的重要：來源外框目標起點 72.92，比種子 75.72 差；Harness 最後 74.12 還低於 Cold Start 75.92，SIM 才到 77.92。來源進步不保證遷移起點進步。NoMemory 的 Cold Start 增分 3.40，比 Full SIM 的 2.20 多，卻終點較低，不能只憑增分排名。

### 5.2 跨模型：同 benchmark，Opus → Gemini

<center><b>表 5：held-out 最終分數（原文 Table 6）</b></center>

| 領域／種子 | Cold Start | Harness Transfer | Problem-Only | Full SIM | SIM − Harness |
|---|---:|---:|---:|---:|---:|
| Coding／AHE | 19.39 | 18.18 | 20.61 | 21.82 | +3.64 |
| 分類／FewShotAll | 82.72 | 80.20 | 81.32 | 83.80 | +3.60 |
| Workspace／ReAct | 82.98 | 73.42 | 79.22 | 84.75 | +11.33 |
| 工程／ReAct | 40.87 | 42.61 | 46.96 | 50.43 | +7.82 |

四個 transfer 的起點在三種記憶條件中分別相同：13.94、77.72、68.41、34.78。Workspace 的 SIM 和 Harness 都從 68.41 開始，最後 84.75 與 73.42；差 11.33 是**分數點**，不是相對百分比，也不能推廣成所有任務固定改善 11.33%。

> [!WARNING]
> 文字分類 Table 5 的 Cold Start 是 75.72 → 75.92，Table 6 是 78.32 → 82.72。兩張表報告的是不同設定快照，不能跨表混成同一個基準或用一張表的分母解釋另一張表。主要條件只有單一 run，也未匹配 token 成本。

### 5.3 十組 paired coding：有一組退步

<center><b>表 6：獨立來源 run 的 paired 最終分數（原文 Table 3；Terminus-2，TB2.1 → TB4）</b></center>

| Run | 共同起點 | 無 SIM | SIM | 差值 |
|---|---:|---:|---:|---:|
| 1 | 18.18 | 20.61 | 22.42 | +1.81 |
| 2 | 16.97 | 17.58 | 19.39 | +1.81 |
| 3 | 17.58 | 20.00 | 20.61 | +0.61 |
| 4 | 18.18 | 18.18 | 23.64 | +5.46 |
| 5 | 17.58 | 18.79 | 20.61 | +1.82 |
| 6 | 19.39 | 20.00 | 23.64 | +3.64 |
| 7 | 18.79 | 20.00 | 21.82 | +1.82 |
| 8 | 18.18 | 20.00 | 19.39 | −0.61 |
| 9 | 19.39 | 18.18 | 23.03 | +4.85 |
| 10 | 19.39 | 20.00 | 22.42 | +2.42 |

9/10 組 SIM 較好。以印出的數字重算：平均 paired 差 2.363 分，四捨五入為 **2.36 分**，符合摘要。印出的 No SIM 均值 19.33、SIM 均值 21.70，直接相減為 2.37；這是先取平均／先四捨五入的順序差，不是效果矛盾。原文報 95% CI [1.05, 3.68]、paired $t(9)=4.06$、$p=0.003$；這裡引用作者統計，基本驗證只重算表列差值及平均，不宣稱重跑原始統計或 benchmark。

### 5.4 多代模型、共用外框與遺忘

原文 Table 1 的 Fresh RSI／CRSI，Gemini 3.5 Flash 是 73.3／76.8、3.8 Flash 是 88.9／90.5，但 4 Argon 是 95.6／94.8。因此在後續三代中只贏兩代；第一代同種子，不能算一次跨代 transfer 成功。

Table 2 共用分類外框的 held-out：分模型外框 B1 = 75.20，unified synthesis S2 = 75.24，sequential CRSI S1 = 74.20，共用種子 B2 = 73.28。0.04 分差是接近的描述，**不是統計等價、不表示每個模型都贏，也沒有成本比較**。

附錄 E.3 的單一 AHE source retention 軌跡中，轉移條件原先 90.22；最後 SIM 88.89、Problem-Only 88.44、Harness 87.56。SIM 仍有遺忘，只是此 run 較少；不能寫成解決災難性遺忘。附錄 F 還顯示有些機制只是保留但未觸發，例如來源拒答處理與化學式 normalization，不能因為程式還在就宣稱有增益。

## 6 總結：交接的是工程經驗，不是永遠正確的規則

SIM 的主要價值是把「程式碼如何變成現在這樣」變成可延續的證據鏈。資料或模型改變時，先看舊理由、舊結果和脈絡，再選擇保留、修訂、替換或移除。相同起點下的主比較，以及 10 組 coding paired run，支持完整記憶有用；案例則提醒被接受的修改也可能沒修好預測問題。

> [!TIP]
> <b>可以借用：把 AI 工作流的每次修補存成實驗卡，而不是只有新版 prompt。</b>記錄錯誤類型、修改 diff、事先預期、逐題實測、模型／資料／工具版本與接受理由。升級模型後先回歸，再調整規則；保留失敗及後來撤回的嘗試。這比讓下一個代理只看到一份「最佳實務」更能避免重試已失敗方案。

> [!WARNING]
> <b>範圍邊界：</b>主要非 coding 領域只有單一最佳化 run；相容介面是前提；完整記憶隨時間增長，本研究未驗證長期壓縮與檢索策略。比較同時改變來源記憶及目標更新，沒有分離兩者獨立貢獻。Workspace 使用固定 Gemini judge，仍可能帶有 judge 偏差；外框自我修改也可能鑽評測漏洞。沒有證據保證無界、無遺忘、無成本的遞迴提升。

## 7 我的筆記

### 重點筆記

> 

### 可以借用的地方

- <b>工具型代理／RAG：</b>將 retrieval budget、輸出 schema、完成閘門、context truncation 分開作實驗，不把所有改動捆成一個看似成功的新 prompt。記憶註明哪個資料和模型；不要把分類任務的 example memory 與改良者的 SIM 混為一談。
- <b>工業 AI／最佳化：</b>把「符合安全／可行性約束」與「品質或成本夠好」分開，保留失敗的改善假說。P8 未成功的結果特別適合當反例，不能只借用其敘事、忽略 0/4。
- <b>預測模型維護：</b>可借用版本脈絡、殘差與修正實驗紀錄，但這是工程延伸，不是原文已測過 forecasting；須保存逐筆觀測與殘差，不能只留一個總誤差就要求 LLM 判斷係數方向。
- <b>最小驗證實驗：</b>固定一套工具流程與來源評測，做出同一個來源外框，然後對新模型或新任務分別跑無記憶／只根因／完整記憶，至少多個獨立來源 run。另保留完全不參與選模的測試集；一起報任務分數、回歸、token、時間及記憶長度。此為建議，並非論文已實作的額外實驗。

### 疑問

- 完整歷史讀入造成的 token 成本，何時會超過減少重試的收益？
- 如果根因名稱相近但錯誤機制不同，由 proposer 自行配對會不會把無關嘗試混在一起？
- 來源記憶與目標持續更新，哪一部分貢獻更大？
- 長序列跨資料與跨模型都改變時，如何防止過時建議獲得不該有的權重？
- 如何用獨立驗證器區分真的修復與迎合評測器？

### 相關

- [原論文 Method](https://arxiv.org/html/2611.18856v2#S3)、[評估與切分](https://arxiv.org/html/2611.18856v2#A2)、[SIM 實作](https://arxiv.org/html/2611.18856v2#A4)、[案例與失敗](https://arxiv.org/html/2611.18856v2#A6)。
- [RSI 綜述筆記](https://hackmd.io/@Yuan1108/HJvRV371Xx)：區分外框改良、權重更新與無界自我改進的不同主張。
- [Darwin Gödel Machine 筆記](https://hackmd.io/@Yuan1108/Sk8C80Qk7e)：對照保留可執行代理分枝，與 SIM 保留問題／改動經驗的不同。

- [[Agent harness]]
- [[Self-Improvement Memory]]
- [[Continual Recursive Self-Improvement]]

<!-- BATCH-RELATED -->
- [【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】](https://hackmd.io/@Yuan1108/SkqzASNxme)
- [【Harness²：Recursive Agent Harnessing for an Open World】](https://hackmd.io/@Yuan1108/rkWQCH4lmx)
- [【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】](https://hackmd.io/@Yuan1108/H1gNRSVlQx)
