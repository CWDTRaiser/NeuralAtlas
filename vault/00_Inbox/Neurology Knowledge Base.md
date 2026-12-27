---
title: Neurology Knowledge Base
aliases: [主題索引 MOC]
tags: [neurology, moc]
status: ai-draft
created_by: ai
created: 2026-11-29
updated:
reviewed:
sources: []
---

# Neurology Knowledge Base

| 編號 | 主題 | 索引 |
| --- | --- | --- |
| 00 | 主題索引 MOC | 本頁 |
| 01 | Epilepsy & EEG | [[癲癇與 EEG MOC]] |
| 02 | Movement disorders | 待建立 |
| 03 | Stroke | 待建立 |
| 04 | Neuromuscular & EMG | 待建立 |
| 05 | Neuroimmunology | 待建立 |
| 06 | Neuroimaging | 待建立 |
| 07 | Cognitive neurology | 待建立 |
| 08 | Neuroanatomy | 待建立 |
| 09 | Clinical cases | 待建立 |
| 10 | Question bank | 待建立 |

新增筆記先放在 `00_Inbox/`。已有內容的主題從本頁連到對應 MOC。

## 來源

- 使用者提供的 00–10 主題架構。

## AI 補充（待審）2026-12-01

- Neuroimmunology／Spinal cord：[[Myelitis and Myelopathy：脊髓炎、機轉與手術性鑑別]]

## AI 補充（待審）2026-12-15

- Neuroimmunology／Neuromuscular：[[Bickerstaff brainstem encephalitis（BBE）]]；比較版：[[Bickerstaff Brainstem Encephalitis 與 Anti-GQ1b 抗體症候群光譜]]

## AI 補充（待審）2026-12-16

- Neuromuscular／GBS 教科書整理：[[BBE、MFS 與 GBS 亞型：教科書觀點整理]]
- Neuromuscular／GBS 亞型（AIDP、AMAN、AMSAN）教科書大綱整理：[[GBS 亞型比較：AIDP、AMAN、AMSAN 與變異型（教科書大綱）]]


## AI 補充（待審）2026-12-28

status:: ai-draft

> [!warning] 可能需要更正
> 頁首 00–10 為舊版編號。依新版 AGENTS.md，已整理的主題筆記直接放入 02–12 對應資料夾。00_Inbox 保留系統文件、總索引、[[待審清單]] 與原始輸入。

### 依資料夾瀏覽

EEG 可從 [[癲癇與 EEG MOC]] 或 [[00 EEG Lectures MOC]] 進入。下表依目前路徑自動更新。

```dataview
TABLE WITHOUT ID key AS "資料夾", length(rows) AS "篇數", rows.file.link AS "筆記"
FROM ""
WHERE regexmatch("^(0[2-9]|1[0-2]) .*", file.folder)
GROUP BY file.folder
SORT key ASC
```

來源依據為 Vault 的 AGENTS.md 與本次確認的搬移清單。
