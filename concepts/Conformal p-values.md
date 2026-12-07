---
title: "Conformal p-values"
tags: [concept, calibration, statistics]
aliases: [共形p值, 共形校準]
papers: ["[[【SynthID-Image：Image watermarking at internet scale】]]"]
related: ["[[Digital watermarking]]"]
---

# Conformal p-values

> [!NOTE]
> 用保留的校準資料判斷新樣本的分數有多極端；有效性依賴校準與待測樣本的交換性等條件，不是模型分數天然具有機率意義。

## 白話解釋

先收集「已知未標記」的分數，再問新分數是否比這些資料都更像有標記。若只有少量校準樣本，就無法表達極小的 p 值。分數同分需要一致的保守計數，不應隨意打破同分來美化誤報率。

## 在 SynthID-Image 的定義

式 (6) 對未標記與有標記兩個假說各建校準集合。若分數越高越像有標記：未標記假說的 p 值數校準分數大於等於新分數的筆數；有標記假說數小於等於新分數的筆數，兩者都是 `(1 + 筆數)/(n + 1)`。

- 最小值 `1/(n+1)`；要有機會小於等於 0.001，至少需每類 999 筆。這是解析度下限，不是足夠樣本量保證。
- `p ≤ α` 排除假說。只保留一個才下結論；兩者都保留或都排除可以拒答。這是教學用集合決策，不是線上產品公開政策。
- 有限樣本／同分時通常是離散、有效或超均勻的 p 值，不應一概稱為連續均勻分布。
- p 值不是「這個假說為真的機率」。分布漂移、對抗攻擊、相關轉換樣本和多重檢定要另外處理。

## 出現在這些論文

- [[【SynthID-Image：Image watermarking at internet scale】]]，§7、式 (6)：同時校準兩個假說並容許拒答。

## 相關概念

- [[Digital watermarking]]：來源追溯中的低誤報判斷應用。
