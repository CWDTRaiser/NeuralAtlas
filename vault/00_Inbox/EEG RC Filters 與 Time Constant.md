---
title: "EEG RC Filters 與 Time Constant"
aliases: []
tags: ["eeg","eeg-technology"]
status: ai-draft
created_by: ai
created: 2026-11-29
updated:
reviewed:
sources:
  - "https://doi.org/10.1111/epi.17448"
  - "https://chatgpt.com/c/6b01ce9d-9758-83ee-a2a0-771f989cc553"
---

# EEG RC Filters 與 Time Constant

## 重點摘要

一階 RC 濾波器的時間常數是 $\tau=RC$，截止頻率為 $f_c=1/(2\pi\tau)$。

## 內容

| 一階串聯 RC 模型 | 取樣位置 | 頻率響應 |
| --- | --- | --- |
| High-pass（EEG low-frequency filter） | 電阻兩端 | 較低頻率衰減較多 |
| Low-pass（EEG high-frequency filter） | 電容兩端 | 較高頻率衰減較多 |

- 電容容抗大小為 $1/(2\pi fC)$。此處的 $f$ 是輸入訊號各頻率成分的頻率，包括腦波、artifact 或電源干擾。
- 在 $f_c$，容抗大小等於 $R$。輸出振幅為通帶增益的 $1/\sqrt{2}$，約保留 70.7%，即下降約 29.3%（−3 dB）。頻率響應連續改變。
- $\tau=0.03\,\mathrm{s}$ 時，$f_c$ 約為 5.3 Hz。若套用此一階 high-pass 模型，低於 5.3 Hz 的成分衰減更明顯。
- High-pass 的理想階躍響應在一個 $\tau$ 後衰減至初始振幅的約 37%。Low-pass 的理想階躍響應在一個 $\tau$ 後上升到終值的約 63%。

## 臨床相關性

判讀慢波或尖波時，記下濾波設定並比較不同設定下的波形。上述計算適用於一階 RC 模型，數位 EEG 的濾波器階數與相位特性依裝置而定。

## 參考來源

- 對話紀錄｜[嬰兒痙攣腦電圖解析](https://chatgpt.com/c/6b01ce9d-9758-83ee-a2a0-771f989cc553)
- [DOI 10.1111/epi.17448](https://doi.org/10.1111/epi.17448)

> [!note] AI 草稿，待人工審閱
> 本筆記整理知識與文獻，供複習使用。臨床判斷依病況與院內流程。


## AI 補充（待審）2026-11-29

status:: ai-draft

令 $x=f/f_c$，一階理想 RC 模型的振幅響應為

$$
|H_{HP}|=\frac{x}{\sqrt{1+x^2}},\qquad |H_{LP}|=\frac{1}{\sqrt{1+x^2}}.
$$

調高 LFF 可削弱慢波並改變波形。調低 HFF 可削弱尖波中的高頻成分與 fast activity。

來源：使用者提供的 `Epilepsy_EEG_Obsidian.zip` 與本篇列出的相關文獻。
