---
title: "Artifacts in EEG recording"
aliases: []
tags: [EEG, ASEPA, 講義, artifacts]
status: ai-draft
created_by: ai
created: 2026-12-12
updated:
reviewed:
sources:
  - "姚俊興醫師 Artifacts in EEG recording (2024/9/18)"
  - "EEG_Lectures_Obsidian.zip :: EEG_Lectures/05 Artifacts.md"
  - "EEG_Lectures_Obsidian.zip :: EEG_Lectures/PDF/Artifacts.pdf"
---

# Artifacts in EEG recording

返回 [[00 EEG Lectures MOC]]

原講義 `Artifacts.pdf`。文中的頁碼標記可在原始 ZIP 裡的 PDF 查閱。

## 概論
- EEG 是高敏感度儀器，容易被電壓更高的其他電活動干擾 `p.1`
- Artifact = 來自腦以外來源的不想要電活動；有些容易分辨，有些非常像腦波 `p.1`
- **Physiological**（病人產生、非腦源）：ocular、muscle、cardiac 等 `p.1`
- **Non-physiological**（外部產生）：environmental、instrumental、technical `p.1`

## 生理性 artifacts
來源：ocular；myogenic、movement 與 tremor；cardiovascular（電性：ECG、arrhythmia/PVC；機械性：pulse、ballistocardiographic）；respiratory；sweat；glossokinetic `p.1`

### 眼動 artifact
- 眼球是 dipole：**角膜正、視網膜負** `p.1`
- **垂直眼動**：向上（閉眼）→ 向下偏轉；向下（睜眼）→ 向上偏轉 `p.1`
- **水平眼動**：向左看 → F7 正、F8 負；向右看 → F7 負、F8 正 `p.1`
- 伴隨 EMG（外直肌、眼輪匝肌），以 vertex reference montage 最清楚 `p.1`
- 圖例：eye blink、eye flutter、lateral eye movements、nystagmus、electroretinogram `p.2`
- **排除方法**：閉眼或注視一點；用手指輕壓眼皮，或在閉合的眼皮上放軟布或棉墊；放眼外電極監測眼動，就容易和 frontal slow waves 區分 `p.3`

### Glossokinetic artifact
- 舌頭是 dipole：**舌尖負、舌根正** `p.3`
- 通常在 delta 範圍（2–6 Hz）；field 很廣，從 F 到 O；下方導程 > parasagittal `p.3`
- 咀嚼、吸吮、吞嚥、說話（lah-lah-lah、lilt-lilt-lilt）；年幼、失智、不合作者常見 `p.3`
- 圖例：swallowing、chewing、sniffling artifact `p.3`

### Myogenic artifact
- **最常見**的 artifact；眼輪匝肌、額肌、顳肌 `p.4`
- 由波寬、形態、頻率容易辨識：20–80 Hz、不刻板、放鬆或睡眠時減少 `p.4`
- 運動障礙：essential tremor、PD、hemifacial spasm、myoclonus；palatal myoclonus（雙耳 clicking tinnitus）`p.4`
- 圖例：PD tremor、搔頭皮、抽痰、運動假影 `p.5`

### Photomyoclonic response
- 每次閃光後 **50–60 ms** 出現 `p.4`
- 額肌與眼輪匝肌收縮，多在額部 `p.4`
- 睜眼或使用神經肌肉阻斷劑後消失；沒有伴隨的 EEG 改變 `p.4`

### EMG potentials vs cortical spikes
- 依形態與頻率區分：EMG 極短（2–20 ms）且尖（20–70 ms），即使紙速調到 60 mm/s 仍然如此；皮質 spike 有獨特形態 `p.6`
- **EMG 睡眠時減少；皮質 spike 睡眠時增加** `p.6`
- 可加放電極確認 `p.6`

### 排除肌電 artifact
- 額肌：輕閉眼放鬆 `p.6`
- 顳肌：張嘴；放鬆技巧（安撫）；按摩該肌群 `p.6`
- 枕肌：頸下墊枕頭 `p.6`
- High frequency filter 調到 35 或 15 Hz `p.6`

### Respiration artifact
- **Type 1**：慢而規律，與呼吸同步，機械性影響通常一個電極的阻抗 `p.6`
- **Type 2**：與吸氣或吐氣同步的慢波或 sharp waves，出現在病人躺著壓到的電極 `p.6`
- 可正可負、週期性；標記：↑ 吸氣、↓ 吐氣 `p.6`
- 圖例：snore、snot（插管鎮靜兒童鼻腔黏液泡泡）`p.6` `p.7`

### ECG artifact
- 規律、與 QRS 同時 `p.7`
- 左正、右負；以耳垂電極（A1、A2）的 referential montage 最明顯 `p.7`
- 嬰兒、肥胖、短頸、心臟肥大者明顯 `p.7`
- **不規則心律與寬 QRS 可能像 EDs** `p.7`

### Pulse artifact
- 電極放在搏動的血管上；central 與 temporal 電極最常見 `p.7`
- 圓鈍的波，像 EEG 活動；**與 ECG 時間鎖定，在 QRS 後延遲 200–300 ms** `p.7`
- 心律不整時像 arrhythmic delta `p.7`

### Ballistocardiographic artifact（心搏衝擊）
- 心血管搏動造成身體微動 `p.7`
- 看起來像 pulse artifact，是與 ECG 時間鎖定的圓鈍波；瘦小病人較常見 `p.7`

### 排除心源性 artifact
- 用 body earth（A1+A2）參考；參考改為 Cz `p.8`
- 稍微移動電極以避開脈搏；改變頭與胸的相對位置 `p.8`

### Sweat artifact
- 原因：室內溫暖潮濕、焦慮緊張、自律神經失調 `p.8`
- 機轉：皮膚阻抗下降；汗中電解質與導電膏作用 → **salt bridge**；汗中的 NaCl 與乳酸和電極金屬反應 → 大的基線漂移；汗腺本身的電位 `p.8`
- **排除**：適當空調、減輕情緒壓力、用酒精擦拭臉與額頭；其他方法都無效時才縮短 time constant（調高 LFF）`p.9`

## 外部產生的 artifacts
- **Environmental**：AC 60 Hz、手機、電視、收音機、電磁波；呼吸器、循環幫浦、點滴；pacemaker、VNS、DBS `p.9`
- **Instrumental**：electrode pop、接觸不良、斷線、移動、salt bridge；機器設定、雜訊 `p.9`
- **Technical**：電極位置錯誤、通道設定錯誤、電極阻抗不相等 `p.9`

### Environmental artifacts
- 類型：electromagnetic interference（電磁干擾）、electrostatic induction（靜電感應）、radio frequency interference（射頻干擾）`p.9`
- 科技發展會帶來新的 artifact，如手機；技術員不易控制 `p.9`

### Electromagnetic interference / AC 60 Hz

延伸閱讀 [[EEG 訊號、Montage 與放大器#Gain、CMRR 與 phase mismatch|CMRR 與 phase mismatch]]、[[EEG RC Filters 與 Time Constant#內容|濾波器與 time constant]]

- AC 電流在 EEG 導線上感應出變動磁場；排除方法：儀器妥善接地、病床或椅子妥善接地 `p.9`
- **原因**：接地不良；電極阻抗很高（>25 kΩ）→ 該電極成為 active ground `p.9`
- 把紙速調到 60 mm/s 計數較易辨識（講義寫「12/200 mm」，意思待確認）；病人端妥善接地可消除；可用 60 Hz notch filter `p.9` `p.10`

### 外在移動 artifact
- **Bed percussion**：5–6 Hz 規律 theta，可「擴散」到鄰近電極，病人移動時可能「evolve」`p.10`
- **Chest percussion**：沒有時空 evolution；類似規律的動作假影 `p.10`
- **CPR**：與 CPR 時間鎖定的規律活動 `p.10`
- 圖例：ECMO、pacemaker、cardiac defibrillator、VNS、intermittent 與 continuous DBS、RNS `p.11` `p.12`

### 儀器與電極 artifact
- Electrode movement、AC、amplifier、capacitor（電容雜訊）、inductive（感應雜訊）、electrostatic、**aliasing**（外來訊號重疊雜訊 = sham frequency）`p.12`
- 圖例：electrode movement、lead movement、cable artifact `p.12`

### 靜電變化（electrostatic changes）
- 靜脈點滴；輸液幫浦馬達（極短的尖銳 transient，有時接同極性慢波）；呼吸器；呼吸器管內積水；收音機、電視、院內呼叫系統、手機的高頻輻射 `p.12`
- 異種金屬也會造成 electrostatic artifact `p.14`

### Ventilator artifact
- 可正可負；可在呼吸速率或兩倍呼吸速率（吸氣與吐氣各一次）出現 `p.13`
- 可為慢而規律或尖銳 `p.13`
- 頭正中時枕部電極較常見；頭偏一側時 temporal 或 parietal 較常見；但任何位置都可能 `p.13`

### 呼吸器管內積水
- 帶靜電的水隨吸吐氣快速振盪 → **額部為主的半規律 alpha、theta 或 beta** `p.13`
- 積水越多，alpha-theta burst 越長；**常被誤認為發作** `p.13`
- 抽痰可矯正；也可加下巴電極監測 `p.13`

### Radio frequency interference
- 標準廣播頻段 530–1700 kHz `p.14`
- 透熱設備：超音波（0.25 與 2 MHz）、短波射頻（1–100 MHz）、微波（915 MHz 或 2.45 GHz）`p.14`
- 用 radio frequency filter 消除 `p.14`

### 排除環境 artifact
- 電極阻抗 <10 kΩ；導線靠攏 `p.15`
- 遠離干擾源（>10 呎）；讓病人與干擾源的方向平行於電磁力線 `p.15`
- EEG 室距離 AC 饋線、變壓器至少 50 呎 `p.15`
- 所有設備共用一個接地點；用接地金屬屏蔽干擾源與機器；屏蔽 EEG 室 `p.15`

## 儀器性 artifacts
- 電極：pop、斷線、salt bridge `p.15`
- 機器設定：筆偏轉、放大器、galvanometer、接地不良、閃光刺激器 `p.15`

### Electrode pop

延伸閱讀 [[EEG 訊號、Montage 與放大器#電極、Impedance 與 artifact|電極阻抗與假影]]

- 頭皮與電極的接面是整個系統中重要又脆弱的一環 `p.15`
- 頭皮與電極間的阻抗或電極電位改變所致 `p.15`
- 原因：接觸不良、電解質塗得不好、斷線、jack box 接觸不良、導電膏乾掉 `p.15`

### Electrode artifact 與腦波的區分
- 電極 artifact **只侷限在單一電極**（或含該電極的通道）；腦波通常會擴散到鄰近電極 `p.15`
- Bipolar montage 中相鄰通道出現 **double 或 triple phase reversal** `p.15`
- 波形對腦波來說很不尋常，且會隨時間改變；**mirror image** `p.15`

### Double phase reversal
- Double 或 triple phase reversal 最常見於 artifact `p.16`
- **在 bipolar chain 中看到 double 或 triple phase reversal，首先考慮 artifact，除非證明不是**（Yamada & Meng 2010）`p.16`
- 例外：SeLECTS 的 horizontal dipole 也可造成 double phase reversal，見 [[02 Epileptiform Discharges#SeLECTS（childhood epilepsy with C-T spikes）]]

## Technical artifacts
- 電極位置錯誤；通道設定錯誤 `p.16`
- **電極阻抗不相等 → 失去 common mode rejection → 記錄到 AC artifact** `p.16`
- 圖例：F8 高阻抗看起來像 focal seizure、active reference artifact、T6 ground loop artifact、明顯單側 suppression `p.16` `p.17`

## Artifact 的可疑特徵
| 可疑特徵 |
|---|
| 活動或波形只侷限在單一通道 |
| 出現在超過一個不相鄰的頭部區域 |
| 複雜波形，double 與 triple phase reversal 交替 |
| 出現在電極陣列 chain 的末端 |
| 不典型的 generalized 波形或電位 |
| 形態與週期完全相同的週期性 pattern |
| 頻率極高或極低（<1 或 >70 Hz） |
| 非生理性 field |
| EKG 導程有相似頻率與形態的活動 |

來源：`p.17`（modified from J Clin Neurophysiol 2011;28:252–263）

## 無 artifact 的記錄環境
- 安靜；舒適的床或椅；不鋪合成地毯；方便控制照明 `p.18`
- 妥善接地與屏蔽；設備與冷氣分開供電 `p.18`
- 舒適的溫濕度，避免出汗、緊張、躁動 `p.18`
- 有經驗、體貼的技術員 `p.18`

## 來源與待審

- [IFCN EEG 詞彙及報告格式，DOI 10.1016/j.cnp.2017.07.002](https://doi.org/10.1016/j.cnp.2017.07.002)
- Pending：需查證（關鍵字：60 Hz「12/200 mm」、設備接地與干擾排除數值、原稿其他引文）。
