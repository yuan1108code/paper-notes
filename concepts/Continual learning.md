---
title: "Continual learning"
tags: [concept, machine-learning, agent]
aliases: [持續學習, 終身學習]
papers: ["[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]"]
related: ["[[Prompt optimization]]"]
---

# Continual learning

> [!NOTE]
> 模型或系統依序吸收新任務與新環境，同時盡量保留先前學會的能力，而不是每次從頭重做。

## 白話解釋

會用新機器，不應因此忘記舊機器；但為了保持所有舊規則完全不動，也可能學不了新操作。這個「學得進新東西」與「保留舊能力」的取捨，稱為 plasticity–stability trade-off。

對 agent 而言，學習不一定是改模型權重。更新提示詞、工具規則、技能與記憶，也會改變行為，並造成相同的干擾與遺忘問題。

## 要分開量測的現象

| 名稱 | 檢查的問題 |
|---|---|
| Plasticity | 新任務到來後，能不能學會？ |
| Backward transfer | 學完新任務後，舊任務變好還是變差？ |
| Forward transfer | 先前學習能否幫助之後的新任務？ |
| Forgetting | 某任務學會後，後續階段是否失去能力？ |
| Memory pollution | 存入的經驗是否過時、錯誤或過度泛化？此項尤其常見於 agent 記憶系統 |

不同 benchmark 的平均方式、基準 checkpoint 與任務權重可能不同；不能只因同名指標就直接比較數字。零遺忘也不等於全部新任務都學會。

## 常見防護

- 保留代表舊任務的 replay buffer，與新任務一起驗證。
- 將專用規則附上清楚、可觀測的觸發條件，避免套到不相關任務。
- 將提案與升版分離，候選勝出後仍要過回歸檢查。
- 保存不可參與反覆選模的最終測試集；有限 buffer 上不退步，不代表整個世界不退步。

## 出現在這些論文

- [[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]：以固定 checklist、方向性後悔、候選池與 Soft-HURT 保護凍結模型外的 harness 更新。理論保證限於 gated-buffer 自評，不是未知任務的安全證明。

## 相關概念

- [[Prompt optimization|提示詞最佳化]]


### 本批相關研究

- [[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]：[guard 筆記動畫](https://hackmd.io/@Yuan1108/H1gNRSVlQx)。
