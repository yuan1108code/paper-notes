---
title: "Agent harness"
tags: [concept, agent, harness]
aliases: ["代理執行鷹架", "代理運作系統"]
papers: ["[[【Harness²：Recursive Agent Harnessing for an Open World】]]", "[[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]", "[[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]", "[[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]"]
related: ["[[Recursive self-improvement]]"]
---

# Agent harness

> [!NOTE]
> 模型外圍讓它能完成工作的運作系統；修改 harness 不等於更新模型權重。

## 白話解釋

語言模型像能理解指令的工作者，harness 是它的操作規程、可用工具、工作記憶、技能與分工方式。相同模型在不同 harness 下，可能因是否真正使用工具、是否驗證交付物，而有不同表現。

## 元件與成本

<center><b>表 1：Harness² 的元件分工</b></center>

| 類型 | 內容 | 成本與界線 |
|---|---|---|
| 常駐上下文 | 系統提示、guardrails、memory、工具說明 | 每次呼叫都占上下文 |
| 按需能力 | skills、scripts | 有觸發條件才載入或執行；腳本與依賴必須存在 |
| 工作分配 | subagents | 額外上下文與推論成本，適合大輸入、小輸出的有界工作 |
| 迴圈控制 | plugin | 工具呼叫／回合邊界生效，與提示模型遵守規則不同 |

Harness 改善要分清楚觀察到的行為、真正答案正確性與未來可轉移性。一次被 selector 採用，不能證明某段規則造成進步。

## 出現在這些論文

- [[【Harness²：Recursive Agent Harnessing for an Open World】]]：任務層改 execution harness，跨題更新 improvement harness 的 library；下一題仍從共同 H₀ 開始。

## 相關概念

- [[Recursive self-improvement|遞迴自我改良]]

## 來源

- R. Xu et al., “Harness²: Recursive agent harnessing for an open world,” 2026, arXiv:2610.14224v1，§2、附錄 D／H。https://arxiv.org/html/2610.14224v1


### 本批相關研究

- [[【RRSI：Regularized Recursive Self-Improvement of Agent Harnesses】]]：[rrsi 筆記動畫](https://hackmd.io/@Yuan1108/SkqzASNxme)。
- [[【Harness²：Recursive Agent Harnessing for an Open World】]]：[harness2 筆記動畫](https://hackmd.io/@Yuan1108/rkWQCH4lmx)。
- [[【Self-Improvement Memory Enables Continual Recursive Self-Improvement】]]：[sim-crsi 筆記動畫](https://hackmd.io/@Yuan1108/rJ_XAHVlXx)。
- [[【GUARD：Stabilizing Recursive Self-Improvement with Regret Guidance】]]：[guard 筆記動畫](https://hackmd.io/@Yuan1108/H1gNRSVlQx)。
