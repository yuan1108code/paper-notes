---
title: "Digital watermarking"
tags: [concept, watermarking, provenance]
aliases: [數位浮水印]
papers: ["[[【SynthID-Image：Image watermarking at internet scale】]]"]
related: ["[[Conformal p-values]]"]
---

# Digital watermarking

> [!NOTE]
> 在影像、文字或聲音中主動嵌入可回復的標記，幫助辨認內容來源；不是直接判斷內容真假。

## 白話解釋

像把一小段識別碼藏在圖片裡，而不是另附一張容易丟失的標籤。不可見浮水印需要在畫質、可承受的後處理與可藏位元數之間取捨。盲式偵測只需要待查內容，不需要原始未標記版本；事後式方法在產生完內容後加標記。

## 實務上要分開的事

- <b>存在性偵測：</b>是否有此系統標記，用 TPR／FPR 評估。
- <b>Payload 回復：</b>藏的識別碼是否讀對，分位元正確率與整碼正確率。
- <b>來源／真實性：</b>讀到來源標記不代表畫面所述為真；讀不到也不能保證真人製作。
- <b>穩健性／安全：</b>抵抗日常壓縮不等於可防白箱攻擊；必須指定攻擊者能力。
- <b>營運：</b>版本、秘密、校準門檻、拒答與 metadata／指紋搜尋的互補證據都需要管理。

## 出現在這些論文

- [[【SynthID-Image：Image watermarking at internet scale】]]，§2–7：post-hoc 影像浮水印、分開偵測與 payload、網際網路規模部署。

## 相關概念

- [[Conformal p-values]]：校準偵測決策，但不提供無條件的攻擊穩健保證。
