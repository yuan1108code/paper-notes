---
title: "【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】"
tags: [paper, agent, recursive-self-improvement, continual-learning, status-inbox]
concepts: ["[[Prompt optimization]]", "[[Continual learning]]", "[[Agent harness]]"]
papers: ["[[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]", "[[【Harness²：Recursive Agent Harnessing for an Open World】]]", "[[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]", "[[【Recursive Self-Improvement in AI：From Bounded Self-Refinement to Autonomous Research Loops】]]", "[[【Darwin Gödel Machine：Open-Ended Evolution of Self-Improving Agents】]]", "[[【Self-Taught Optimizer (STOP)：Recursively Self-Improving Code Generation】]]"]
---

# 【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】

<center><b>資訊表</b></center>

| 項目 | 內容 |
|---|---|
| 作者 | Minghe Zhang、Xuetao Kang（共同第一作者）、Yifei Ming、Yanfei Chen、Han Yu、Yufan Zhuang、Chen-Yu Lee |
| 單位 | Google Cloud |
| 年份／狀態 | 2026；arXiv 預印本，未將其視為已通過同儕審查 |
| 選讀版本 | arXiv:2611.23476v1，2026-11-17；涵蓋主文、附錄 A 證明、B 實作與提示詞、C 額外實驗 |
| 連結 | [摘要](https://arxiv.org/abs/2611.23476) · [v1 全文 HTML](https://arxiv.org/html/2611.23476v1) · [v1 PDF](https://arxiv.org/pdf/2611.23476v1) |
| 引用（IEEE） | M. Zhang et al., “GUARD: Stabilizing recursive self-improvement with regret guidance,” 2026, *arXiv:2611.23476*. |
| 動畫 | [互動動畫](https://papers.poyuanchu.com/2026-zhang-guard/) |
| 類型 | 凍結模型權重、持續修改 agent harness 的方法與實證研究 |
| 圖片授權與來源 | 原稿為 arXiv perpetual non-exclusive license；下方使用作者公開 HTML 圖片原址，不另行宣稱圖片採 CC 授權 |
| 程式碼 | 附錄 B.3 表示計畫在核准後釋出；本筆記不補造 repository 連結，也未進行作者程式深度稽核 |
| 研究相關度 | 5 / 5：可直接借用至 RAG 工具流程、工業 AI agent、技能與記憶更新的回歸防護 |

> [!NOTE]
> <b>一句話：</b>讓 agent 自己改操作手冊時，先分清「這次改壞的舊能力」和「一直不會的缺口」，再以同批任務比較候選版本，只有收益足以抵銷傷害才升版；模型權重從頭到尾不動。

## 1 背景：為什麼越反省，反而可能越差？

### 1.1 改的是 harness，不是模型大腦

Harness 是包住語言模型的操作系統：提示詞、工具規則、技能檔、記憶與流程控制。同一個模型是否先查 ID 再寫入、工具失敗後是否修正正確欄位，都受這一層影響。遞迴自我改進（recursive self-improvement，RSI）把執行經驗轉成持久修改，下一輪再用更新後的手冊工作。

這和微調不同：GUARD 凍結基礎模型，只編輯可讀的 Markdown playbook，裡面可以包含 `SKILL.md`、`MEMORY.md` 與送出前檢查。對只能透過 API 使用的模型，這比更新權重容易部署、檢查與回復。

### 1.2 自我更新有三種常見失敗

- <b>局部過擬合／過度觸發：</b>某次付款失敗後，加上「所有任務結束都再執行一次寫入」；最近案例修好，原本成功的流程卻重複付款。
- <b>災難性遺忘：</b>新工具或新領域到來，重寫手冊時把先前學會的例外刪掉。
- <b>記憶污染：</b>把一次事件當永久偏好，或讓互相矛盾、過時的規則越存越多。

只看總分不容易知道發生哪一種：兩個版本同樣 70 分，可能是都不會日期篩選，也可能是修好日期卻改壞收件人。自由文字反省也可能把兩者混在一起。

### 1.3 與既有方法的差別

Reflexion、ExpeL 等以文字反省或記憶累積經驗；GEPA 以反思和候選搜尋優化提示；Meta-Harness 搜尋 harness；RRSI 使用反思、修剪與分數帶控制。GUARD 的主張不是「反思無用」，而是反思必須知道**修改方向與退步來源**，並讓候選勝出和准許升版成為兩個不同決策。

> [!WARNING]
> 本文的 grader-free／reference-free 只表示適應時不能讀標準答案、隱藏測試、官方 rubric 或 oracle skill。它仍使用模型自評、任務分布、工具 schema 和 sandbox 狀態，並非沒有監督訊號，也不是完全客觀的自我證明。

## 2 核心想法：把寫心得，改成受控升版

完整流程分成四段：

1. <b>Self-Review：先登記驗收條件。</b>在 Turn 0、agent 還沒執行之前，從任務和工具 schema 產生固定的原子檢查，例如「只寫入指定收件人」「ID 必須有效」「同一項目不可重複新增」。
2. <b>Analyze：看哪條剛被改壞。</b>比較前後版本對同一條件的服從率，區分新退步、舊缺口與已掌握條件；已掌握規則需要保留。
3. <b>Propose：同場比較多個候選。</b>從同一 incumbent 與經驗包抽樣多份手冊，在相同任務上比較；最好和最差候選的差異用來改寫下一輪提案提示。
4. <b>Gate：贏了也不一定升版。</b>通過 Soft-HURT 才取代現任版本；孤立的規則誤觸可以先補 `[iff 條件]`，重測後再決定。被拒絕的改動進 ledger，避免反覆提出同樣壞主意。

<center>
<img src="https://arxiv.org/html/2611.23476v1/fig_wiki_ued_pipeline.svg" alt="GUARD 的四階段適應迴路與單次測試部署" width="100%">
<br>
<b>圖 1：檢查、後悔排序、候選池與升版閘門（原論文 Figure 2）</b>
</center>

> [!NOTE]
> <b>圖 1 怎麼看：</b>左側虛線框是適應階段，深綠、橘、綠與紅四欄依序是自評、Analyze、候選選擇與 Soft-HURT。下方 playbook vault 把升版手冊與拒絕紀錄帶回下一輪。右側測試部署只保留凍結模型和最後手冊，自評、候選池與閘門都關閉；不是每題測試都試兩次再挑答案。

關鍵直覺像軟體升版：不能因新功能展示成功，就直接覆蓋正式版本；要保留 regression tests，確認舊功能還在。GUARD 另把「哪條測試剛退步」回饋給提案者，修正規則的適用範圍，而不是無差別刪掉新技能。

## 3 技術細節：公式如何決定修什麼、升不升？

### 3.1 兩層自評與分數（§4.1，式 2）

第一層用暫時 sandbox 的執行結果檢查可驗證條件：欄位、識別碼、狀態變化、重複寫入。第二層讓模型逐條檢查語意條件，必須由 prompt、輸出、工具軌跡和狀態差異提供理由。無法解析的判決算失敗或退回確定性檢查；未設定的檢查不納入分母。

若有 $N$ 條實際評分條件，$r(\tau,c)\in\{0,1\}$：

$$S(\tau)=100\frac{\sum_c r(\tau,c)}{N}.$$

嚴格分數為：

$$S^{\mathrm{strict}}(\tau)=\begin{cases}0,&\text{阻斷性 sandbox 錯誤}\\100,&\text{全部條件通過}\\S(\tau)/2,&\text{其餘情況}.\end{cases}$$

連續分數保留局部進展；嚴格分數則讓完整完成更重要。阻斷性錯誤優先，即使部分語意條件通過，也不能當成功執行。

### 3.2 方向性後悔：新退步加上未解缺口（§4.2，式 3–4）

服從率 $o_c(W)$ 是版本 $W$ 在有評分該條件的軌跡中，通過的比例。比較前一版與現任版：

$$\Delta_{\mathrm{hurt}}(c)=\max(0,o_c(W_{t-2})-o_c(W_{t-1})),$$
$$\Delta_{\mathrm{gap}}(c)=1-o_c(W_{t-1}),\qquad P(c)=\Delta_{\mathrm{hurt}}(c)+\Delta_{\mathrm{gap}}(c).$$

<center><b>表 1：單次二元評分下的優先值（依式 4 計算）</b></center>

| 前版 → 現任 | 新傷害 | 未解缺口 | 優先值 | 意義 |
|---|---:|---:|---:|---|
| 1 → 0 | 1 | 1 | 2 | 新改壞，優先縮限誤觸規則 |
| 0 → 0 | 0 | 1 | 1 | 舊缺口，仍要補能力 |
| 1 → 1 | 0 | 0 | 0 | 已掌握，固定保留 |
| 0 → 1 | 0 | 0 | 0 | 新學會，也要保留 |

這不是對損失函數做梯度下降，而是讓文字提案者知道應該保護與處理什麼。候選被拒後，execution-scored runner 可以用「現任對被拒候選」的差異指出被拒版本改壞之處，但 gap 與 pinning 仍以正式 incumbent 為準；PAST 的 critic scoring 則比較連續 incumbents。

> [!WARNING]
> 「任何新退步都排第一」只在單次二元評分的指定條件下成立。多次 rollout 的服從率可為小數：$1\to2/3$ 的優先值是 $2/3$，低於一直失敗 $0\to0$ 的 1。論文 Proposition 1 明確保留這個取捨；不能把二元案例的結論泛化。

### 3.3 同任務候選池，不是 GRPO 訓練（§4.3，式 7–10）

候選 $m$ 先在相同任務集上取得平均連續分數與嚴格分數。若單題分數增加／減少**超過** $\delta_{\mathrm{noise}}$，分別進入 helped 集 $Q_m^+$／hurt 集 $Q_m^-$。附錄 B 固定噪聲門檻為 15 分，不是相對百分比。

$$R_m=\bar S_m^{\mathrm{strict}}+\tfrac14\bar S_m-3.5|Q_m^-|+1.5|Q_m^+|,$$
$$\hat A_m=\frac{R_m-\mu_R}{\sqrt{\frac1M\sum_j(R_j-\mu_R)^2}+10^{-6}}.$$

候選池內標準化只用於排名；$\arg\max\hat A_m=\arg\max R_m$，不會更新模型權重，也沒有 GRPO 的 clipping 或 KL 損失。當 $M=2$ 且不相等時，兩個標準化分數接近 $+1,-1$。

附錄 B.4 的實例：現任連續均分 75。候選 1 的連續／嚴格均分為 93.75／84.375，幫助 1 題、傷害 0 題，$R_1=109.3125\approx109.31$；候選 2 為 68.75／46.875，幫助 1 題、傷害 3 題，$R_2=55.0625\approx55.06$。候選 1 的淨收益為 18.75、Hurt 為 0，所以升版。

最好與最差候選的規則、提示與分數形成對照，再產生 exploitation 與 scope-narrowing 提示。第一輪所有候選使用相同的 domain-agnostic seed，差異來自抽樣，不是預設兩種專家角色。

### 3.4 Soft-HURT 的真正比較量（§4.4，式 11–13）

設同一 gated buffer 有 $Q$ 題，$d_q=S_q(\widetilde W)-S_q(W)$：

$$\mathrm{Hurt}=\frac{1}{Q}\sum_{q:d_q<-\delta_{\mathrm{noise}}}(-d_q),\qquad \mathrm{Lift}=\frac1Q\sum_qd_q.$$

注意 Hurt 的分母是**全部任務數**，不是 hurt 題數；15 分只是決定哪些題進集合，進去後累加完整跌幅，不是只算超過門檻的部分。基本閘門要求：

$$\mathrm{Lift}>\mathrm{Hurt}.$$

參數化版本還要求 $|Q^-|\le h_{\max}$；若有 hurt，至少有一題 helped，並且：

$$\mathrm{Lift}>\max(\mathrm{Hurt},\mu_{\min}\mathbf1[|Q^-|>0]).$$

附錄 B 預設 $h_{\max}=1,\mu_{\min}=1.5$。多階段工具與 drift 的未修補候選更保守，使用 $h_{\max}=0$；允許孤立退步時最多做一次 `[iff]` 修補，重新執行後用 $h_{\max}=1,\mu_{\min}=0$ 檢查。專業套件又有不同 hurt 預算、margin 與至少兩題 helped，不能將單一參數當所有實驗通用。

原文 Box C.1 的 workflow 候選在 24 題 buffer 上 Lift=6.25、Hurt=6.25，並傷害 4 題。因嚴格大於不成立，必須拒絕；不能因平均變好就直接接受。

`[iff]` 的意思是「只在明確條件成立時」：例如只有 SQLite 任務確實出現年份條件，才把不支援的 `YEAR(col)` 改成 `STRFTIME('%Y',col)`，而不是所有資料庫一律套 SQLite 語法。這個具體例子來自 Box C.1；規則的條件與資料鏈需要完整，不能編造預設值或在最後回覆階段觸發額外寫入。

### 3.5 理論與成本邊界（§4.5、附錄 A／B.5）

- <b>Theorem 1：</b>固定 gated buffer 上，每次升版的自評均分增加；拒絕則保留原版。只對此量可做 telescoping。buffer 隨階段改變、任務分布漂移或用更長歷史重評時，不能直接推出全域單調性。
- <b>濃縮界：</b>依賴條件獨立、次高斯誤差與有限候選數等假設；作者明說在目前 benchmark 題數上不是非空泛的有限樣本安全證書。
- <b>Theorem 2：</b>若所有未解 invariant 都確實被 checklist 捕捉、每輪有最低修復量、成功有下界且解過不退步，密集檢查可去掉被動發現稀有規則的 $1/\epsilon$ 代價。這不表示 checklist 必然完整，也不表示優先公式單獨造成全部加速。
- <b>成本：</b>固定任務集 execution scoring 為 $O(TMQ)$ rollouts，平行深度 $O(TQ)$；兩層語意檢查還需要模型呼叫。逐階段累積訓練題數時，可變成 $O(T^2Mq)$。測試只跑一次且手冊長度有界，並不代表適應免費。
- <b>記憶：</b>$O(1)$ 是相對於輪數、在 playbook、ledger 讀回視窗和 contrast 都有上限時的 active context；不代表磁碟歷史或未裁切的 critic 全部歷史永遠固定大小。

## 4 實驗設定：不要混在一起比較的四種場景

<center><b>表 2：資料、模型與評估協定（§5、附錄 B／C）</b></center>

| 場景 | 任務／切分 | 模型與主要觀測 |
|---|---|---|
| PAST-Bench | 12 家族，記憶、SOP、多輪更新；每 teach/update episode 一輪 | 主表 gemini-3.8-flash solver＋claude-opus-5-5 reviewer/distiller；另做兩組模型完全相同的設定；用單次 joint critic 評 incumbent 和候選，不重跑全部 session |
| EvoHarnessBench hosted Calendar | 18 train、43 test；v1–v3，cohort 題數 29／10／4 | 所有角色皆 Gemini 4；每題 8-step cap；測試 pass@1 |
| EvoHarnessBench local 五領域 | 97 train、236 test，16 stages；Calendar、Drive、CSM、HR、ITSM | flash solver＋opus reviewer/distiller；15-turn cap；held-out ACC 與 Solved 分開 |
| Drift Gauntlet | 四種 drift，共 12 blocks；每 block 30 adaptation，每 group 30 held-out | 所有角色 Gemini 4；24 題 gate buffer 搭配最多 10 題同 signature reservoir replay；按公開 tool/schema signature 路由規則 |
| 專業套件 | PRBench-Legal & Harvey LAB、Fin-Rate & Ledger；各 24 train、16 frozen DEV，每題 2 trials、3 adaptation rounds | flash＋opus；train 自評 gate，DEV 才用封存 rubric；critical 失敗會限制 Official score，另報 Uncapped |
| Propose 控制實驗 | ITSM tools 73 題＋skills 59 題，合計 132 test，每題 3 replicates | 全角色 Gemini 4；相同 Analyze／Gate，比較單候選、等總候選預算 sequential 與 parallel；此實驗固定 seed，關閉跨輪 ContrastEvolve |

Accuracy（ACC）可以是題目內檢查的平均，不等於完整解對率；Solved 是嚴格完成。BWT 看學新階段後舊 cohort 的變化，FWT 看新階段的轉移，hosted 與 local 定義不完全相同。Drift 的 post-block forgetting 是某 group 完成其學習 block 後的最差變化；stability 還含學習前干擾，因此忘記為零，不代表 stability 必為零。

適應時剝除 reference、test case、verifier、rubric；最終測試凍結手冊，不開候選池、self-review 或重試。Drift 所有方法都按「任務＋實際渲染手冊」memoize 測試 rollout，避免重抽樣造成假遺忘；這同時限制了對全新隨機種子的推論。

## 5 結果：更穩，但不是每個指標都最好

### 5.1 Hosted Calendar：準確率提高、token 下降，不是延遲下降

<center><b>表 3：EvoHarnessBench hosted，全角色 Gemini 4（原 Table 2）</b></center>

| 方法 | ACC | Solved | tokens／task | calls／task | latency／task |
|---|---:|---:|---:|---:|---:|
| No-Evolve | 71.91% | 48.84% | 131,032 | 14.47 | 221.6s |
| MemToolAgent | 68.00% | 51.16% | 82,426 | 15.84 | 239.2s |
| RRSI | 74.28% | 51.16% | 84,519 | 13.19 | 613.1s |
| GEPA | 70.69% | 48.84% | 85,156 | 17.05 | 159.1s |
| Meta-Harness | 74.52% | 51.16% | 78,705 | 14.19 | 220.0s |
| GUARD | 80.80% | 58.14% | 59,651 | 11.21 | 233.8s |

GUARD 相對 No-Evolve 增加 **8.89 個百分點 ACC**，token 減少 <b>54.48%（約 54.5%）</b>，calls 減少約 22.53%。但 latency 從 221.6 到 233.8 秒，反而增加約 **5.51%**。token 節省不能轉述成相同比例的牆鐘加速。

BWT Score／Pass 為 +0.85／+2.56 pp，FWT=0。後兩階段 gate 棄權，因此 FWT=0 是保留原手冊，不是又學會新能力。全部改善來自 Stage-v1 的 2,315 字元 playbook。

> [!WARNING]
> Table 2 是在同一 test split 評估過五種 hosted 配置後的最終版本；五種 ACC 範圍 75.57–80.80%，均分 77.09%。不能把 80.80% 當完全未接觸的單一預註冊設定。對 No-Evolve 的配對 p=0.008；對 Meta-Harness p=0.11、95% CI [-0.4,+14.5] pp，不支持對最強基準皆顯著勝出。只有 43 題，v3 cohort 更只有 4 題。

### 5.2 PAST：改善寫入品質，不是所有分數都贏

<center><b>表 4：PAST-Bench 跨 12 家族；flash solver＋opus reviewer/distiller（原 Table 1 摘錄）</b></center>

| 方法 | Task | Proc. | Mech. | Update | Write precision | Pollution（低好） |
|---|---:|---:|---:|---:|---:|---:|
| No-Evolve | 0.372 | 0.427 | 0.454 | 0.278 | 0.000 | 0.000 |
| Hermes+ | 0.852 | 0.808 | 0.840 | 0.791 | 0.724 | 0.167 |
| RRSI | 0.809 | 0.714 | 0.725 | 0.901 | 0.438 | 0.500 |
| GEPA | 0.858 | 0.815 | 0.837 | 0.777 | 0.719 | 0.167 |
| Meta-Harness | 0.812 | 0.677 | 0.739 | 0.903 | 0.479 | 0.500 |
| GUARD | 0.854 | 0.830 | 0.878 | 0.924 | 0.776 | 0.167 |

GUARD 的 Task 比 GEPA 低 0.004；優勢更集中於更新、機制與寫入精準度。Pollution=0.167 是**持續學習方法間的並列最低**，不是完全無污染；不寫記憶的 No-Evolve 是 0。程序家族 PC01／03／04 的 GUARD pollution 才是 0（Table B.3）。表 B.4 的部分未校正 sign tests 小於 0.05，但 18 組比較的 Holm 校正後無一保留顯著性。

PAST 的 critic-scored 24/24 winners 都獲准，無法由此衡量 gate 辨別壞候選的能力；不能把它和 execution-gated promotion 混成同一項證據。

### 5.3 Drift：四種 stream 都不忘，不代表每種最後都第一

<center><b>表 5：Drift Gauntlet，全角色 Gemini 4（原 Table 3／C.4）</b></center>

| 方法 | 四 stream macro Final Mean | 平均 post-block forgetting | block drops |
|---|---:|---:|---:|
| No-Evolve | 69.92% | 0.00 pp | 0/12 |
| Hermes+／MemToolAgent | 70.31% | -5.59 pp | 5/12 |
| RRSI | 67.92% | -8.11 pp | 8/12 |
| GEPA | 72.40% | -1.09 pp | 3/12 |
| Meta-Harness | 71.21% | -0.07 pp | 4/12 |
| GUARD | 73.22% | 0.00 pp | 0/12 |

GUARD 四 stream 最終平均依序為 workflow 70.00%、topic 70.00%、domain 78.69%、compound 74.17%。其中 domain 仍低於 GEPA 的 79.31%；其價值在穩定累積而非所有局部最佳。四 stream macro 相對 No-Evolve 增加 3.30 pp；相對 GEPA 為 0.82 pp。Macro 對四 stream 等權，不是直接把所有題目混成同一分母。

<center>
<img src="https://arxiv.org/html/2611.23476v1/fig_drift_gauntlet_guard_3panel.svg" alt="持續學習軌跡、指標分解及可塑性對遺忘的取捨" width="100%">
<br>
<b>圖 2：學得更多，同時避免學完後退步（原論文 Figure 5）</b>
</center>

> [!NOTE]
> <b>圖 2 怎麼看：</b>左圖橫軸是正規化 checkpoint，縱軸是相對起點的 macro 增益；深綠星號 GUARD 逐步上升，最終 +3.30 pp。中圖分開 terminal gain、mean gain、plasticity 與 retention；右圖橫軸是 forgetting loss，越靠右越低，縱軸是 plasticity，越高越好。GUARD 在零遺忘位置仍有約 +4.55 pp plasticity。這裡的「不忘」不是所有未來任務安全保證。

規則 routing 可能影響比較：GUARD 依可見介面 signature 分區，基準多用全域 playbook。附錄 B 的對稱 routing control 仍讓 GUARD 領先；拿掉 GUARD routing 時 Final Mean=72.35%、仍為零 post-block forgetting。因此改善不全來自 routing，但也不應忽略這個系統組件。

### 5.4 消融與小型專業套件

<center><b>表 6：五領域 local 消融，flash＋opus（原 Table C.7）</b></center>

| 設定 | Macro ACC | Macro Solved | 退步領域 |
|---|---:|---:|---:|
| No-Evolve | 65.81% | 37.73% | 0/5 |
| GUARD | 66.46% | 38.31% | 0/5 |
| 拿掉 Analyze | 59.13% | 32.92% | 2/5 |
| 拿掉 Soft-HURT | 56.11% | 28.27% | 3/5 |

拿掉 Analyze 同時拿掉 paired ranking、pinning 和 trace contrasts，下降 7.33 pp；不能將這列解讀成只驗證某一個公式。拿掉 gate 下降 10.35 pp，但完整 GUARD 對 static 的 macro 優勢只有 0.65 pp。CSM 的 ACC 從 59.80% 到 61.40%，Solved 卻從 30.56% 降到 25.00%（Table C.5）：某指標無退步不代表所有指標無退步。

在 Table C.8 的全 Gemini 4、132 題 ITSM pooling 控制下，parallel 的 pooled task ACC=81.08%，等候選預算 sequential=78.85%，差 2.23 pp（作者配對 p=0.0267）。Ledger entries 由 11 降到 4，重算減少 63.64%，約 64%；這是**拒絕紀錄數**，不是所有拒絕 stage 數從 11 變成 4。此實驗固定 seed 且不跨輪更新提示，不能用來單獨證明 ContrastEvolve 的增益。

專業套件（Table C.3）GUARD 的 Official：Legal 59.48%→66.67%，Fin-Rate & Ledger 37.50%→50.00%。後者 16 題、兩題 ledger 改善，CI [+0.00,+31.25] 接觸 0，p=0.50；fin_rate 本身仍 12.50%。不是每個專業子領域都提升。

> [!WARNING]
> 「19/19 execution-gated promotions 無退步」的比較基準是**當次 active cohort/group 對初始 W₀**，其中 15 次嚴格提升、4 次同分；不是 19 次都逐次勝過前一版，也不是每次對所有歷史任務逐題無退步。CSM v2 對 CSM v1 的增量沒有獨立列出；HR 後續還曾回復 W₀。理論只保 gated-buffer 自評，held-out 成效屬實驗觀察。

## 6 總結：值得借的是防護流程，不是「自我改進必然安全」

GUARD 把可讀手冊更新變成具備版本、固定檢查、差異診斷、候選競爭與回退機制的工程流程。其優點是不用改權重，部署時仍只跑一次；實證顯示能降低持續更新的遺忘與規則污染。

最重要的界線是：<b>自評正確性、buffer 代表性與評估指標決定保證有多大。</b>15 分以內的小退步不進 hurt 集；有限 replay 也可能漏掉稀有案例。手冊有界、引用過時、語意 grader 偏差與分布外任務都可能破壞實務效果。較高自評不是外部真實任務品質的充分條件。

> [!TIP]
> <b>可借用的方法：</b>在 RAG／工業 agent 更新 prompt 或 skill 前，先將資料引用正確、工具參數合法、實際狀態已寫入、不得重複動作分成固定檢查；同時保存「曾經成功的 guard slice」與「新錯誤的 fix slice」。把全域規則改成可觀測的條件規則，讓模型提出修正、讓可執行驗收決定升版，並保留一個從未參與反覆選模的最終測試集。

## 7 我的筆記

### 重點筆記

>

### 可以借用的地方

- <b>RAG：</b>把「找對文件」「引用支持答案」「沒有舊版本污染」拆成獨立條件。新檢索策略不只看平均回答分數，還要 replay 已經答對的案例。
- <b>工業 AI agent：</b>以 PLC／MES／資料庫介面的公開 schema 作為 routing signature；有真實寫入的測試必須使用隔離 sandbox，不能為了回歸測試重做正式設備操作。
- <b>預測與最佳化：</b>用跨產品、跨時段或不同 operating regime 的 guard buffer 保護既有能力；需注意時序洩漏，不能反覆用最終測試集挑規則。
- <b>實驗設計：</b>同時報 ACC、完整完成率、耗用和延遲；「省 token」與「更快」分開驗證。可比較全域手冊、條件式手冊、只有 gate、完整 Analyze＋Gate 四種基準。

### 疑問

1. checklist 若漏掉罕見安全條件，怎麼增加外部、確定性驗收而不讓 rubric 洩漏？
2. 固定 15 分 noise floor 對不同 checklist 長度是否公平？單題四條與八條條件的刻度不同。
3. replay sampling 多大才足以覆蓋高風險例外？是否應按傷害嚴重度而非均分決定 hard veto？
4. 在手冊與候選預算相同、足夠多隨機種子且真正未看過的 test split 上，穩定性與成本優勢能否維持？
5. 何時應允許少數任務退步來換全局收益，何時應用 h_max=0 或不可妥協的硬性安全條件？

### 相關

- [[Continual learning|持續學習]]：新能力、舊能力保留與分布漂移必須分開量測。
- [[Prompt optimization|提示詞最佳化]]：GUARD 的搜尋對象是整個可讀 harness，而非單一答案。
- [Meta-Harness 原文](https://arxiv.org/abs/2603.28052)：本文相關方法；目前知識庫沒有對應筆記，不補造網址。

- [[Agent harness]]

<!-- BATCH-RELATED -->
- [【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】](https://hackmd.io/@Yuan1108/SkqzASNxme)
- [【Harness²：Recursive Agent Harnessing for an Open World】](https://hackmd.io/@Yuan1108/rkWQCH4lmx)
- [【Self-Improvement Memory Enables Continual Recursive Self-Improvement】](https://hackmd.io/@Yuan1108/rJ_XAHVlXx)
