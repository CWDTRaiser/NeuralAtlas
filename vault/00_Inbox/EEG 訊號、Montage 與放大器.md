---
title: "EEG 訊號、Montage 與放大器"
aliases: []
tags: ["eeg","eeg-technology"]
status: ai-draft
created_by: ai
created: 2026-11-29
updated:
reviewed:
sources:
  - "https://doi.org/10.1111/epi.17448"
  - "https://doi.org/10.1097/WNP.0000000000000308"
  - "https://chatgpt.com/c/6b0ad8bd-e3a0-83ee-bfa0-82420be4656d"
  - "https://chatgpt.com/c/6b06ee57-fb20-83e8-87ef-91ccc91cc715"
  - "https://chatgpt.com/c/6acf1fff-d7c4-83ee-aa82-e2fc2784ef08"
---

# EEG 訊號、Montage 與放大器

## 重點摘要

每個 EEG 導程顯示兩個輸入的電位差。先確認導程順序與顯示極性，再用不同 montage 檢查電位場。

## Montage、極性與定位

- 在採用 negative-up 的顯示設定下，若導程定義為 $V_1-V_2$，第一輸入比第二輸入更負時，波形向上。
- 以 Fp1–F7、F7–T7 為例，若瞬間只有 F7 變負，兩條相鄰 bipolar 導程會往相反方向偏轉。Phase reversal 指向共用電極附近在該鏈上的相對極值。再用 referential 或 transverse montage 檢查分布及極性。
- 在 10–20 系統，F7、T7 和 F3、C3 可作為左前顳與左額區的比較起點。後顳頂枕區則可比較 P7、P3、O1 周圍。實際定位依整個 field、montage 與相鄰電極的表現。
- Reference 參與差動量測。Patient ground 或 bias 的接法取決於設備設計。參考電極本身的活動也會出現在使用該參考的多個導程。

## Gain、CMRR 與 phase mismatch

- 硬體 gain 放大輸入差值。顯示 sensitivity（常以 μV/mm 表示）決定固定電壓在畫面上的高度。硬體各級如何分配 gain 需看設備電路。
- CMRR 是差模增益與共模增益的比值，常以 dB 表示。輸入路徑阻抗或頻率響應不一致時，共模干擾可轉成差模殘留。
- 理想等振幅、同頻率正弦波相減的振幅為 $2A|\sin(\phi/2)|$。相位差 0° 時完全抵銷，90° 時剩 $\sqrt{2}A$。兩路分別相移 +90° 與 −90° 時，相對相位差為 180°，在相加時抵銷。
- 高 CMRR 仍需搭配電極接觸、線路對稱性與足夠的前端動態範圍。輸入已飽和或干擾已轉成差模時，單靠提高 CMRR 無法還原原訊號。

## 電極、Impedance 與 artifact

- 電極極化涉及電極與電解質介面的電位變化。接觸突然變動可能產生 electrode pop，並同時影響所有共用該電極的導程。比對受影響導程、波形突變及周邊有無合理電位場。

## 待查證

- Pending：需查證（關鍵字：原對話放大器電路圖、各級 gain、patient ground、reference）。對話附件的圖面未取得。
- Pending：需查證（關鍵字：analog EEG recording-pen damping 10 percent overshoot calibration）。原對話的 10% 數值需核對教材與設備規格。

## 參考來源

- 對話紀錄｜[EEG 極性判斷解說](https://chatgpt.com/c/6b0ad8bd-e3a0-83ee-bfa0-82420be4656d)
- 對話紀錄｜[解釋 EEG 增益](https://chatgpt.com/c/6b06ee57-fb20-83e8-87ef-91ccc91cc715)
- 對話紀錄｜[EEG額顳區導程判讀](https://chatgpt.com/c/6acf1fff-d7c4-83ee-aa82-e2fc2784ef08)
- [DOI 10.1111/epi.17448](https://doi.org/10.1111/epi.17448)
- [DOI 10.1097/WNP.0000000000000308](https://doi.org/10.1097/WNP.0000000000000308)

> [!note] AI 草稿，待人工審閱
> 本筆記整理知識與文獻，供複習使用。臨床判斷依病況與院內流程。


## AI 補充（待審）2026-11-29

status:: ai-draft

- 舊命名 T3/T4 對應 T7/T8，T5/T6 對應 P7/P8。顯示靈敏度為 7 μV/mm 時，70 μV 的波形偏移為 10 mm。
- 線性差動模型為 $V_{out}=A_d(V_1-V_2)+A_{cm}(V_1+V_2)/2$，且 $\mathrm{CMRR}_{\mathrm{dB}}=20\log_{10}|A_d/A_{cm}|$。
- 若把接觸電位突變近似成階躍，經一階 high-pass 後的回復尾端可用 $V(t)=V_0 e^{-t/(RC)}$ 示意。實際 electrode pop 的形狀也取決於電極介面與儀器。

來源：使用者提供的 `Epilepsy_EEG_Obsidian.zip` 與本篇列出的相關文獻。
