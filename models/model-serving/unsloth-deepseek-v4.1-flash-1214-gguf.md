---
name: "DeepSeek-V4.1-Flash-1214 GGUF（UD-IQ1_M）"
genre: "model-serving"
url: "https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF"
model: "unsloth/DeepSeek-V4.1-Flash-1214-GGUF"
license: "mit"
downloads: 1735781
likes: 576
created: "2026-12-14"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "Abyss 1.3.268での実行、RAM 82 GBとSSDの分割利用、DSpark draftの利用は投稿者の記述であり、モデルカードでは確認できていない。実行条件や再現性は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2135006802190516451"]
fetched_at: "2026-12-22T00:00:00+09:00"
---

# DeepSeek-V4.1-Flash-1214 GGUF（UD-IQ1_M）

## 出来ること

- DeepSeek-V4.1-Flash-1214のGGUF量子化モデルを配布。モデルカードにはUD-IQ1_M（約250 GB）を含む複数の量子化版が掲載されている。

## 目的・背景

- 投稿者はUD-IQ1_M版をAbyssで使用し、モデルの一部をRAMに置き、残りをSSDから読む構成を報告している。これは投稿者の報告で、配布元による動作保証ではない。

## 収録ファイル

- UD-IQ1_Mは複数のGGUF分割ファイルとして掲載されている。モデルカード上の容量表示は約250 GB。

## 実行条件

- モデルカードはUD-IQ1_Mの容量を約250 GBと記載している。Abyss、RAM/SSD分割、必要メモリ量などの具体的実行条件は配布元資料から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードは推論手順としてinferenceフォルダを参照するよう案内している。投稿者はAbyss 1.3.268での利用を報告しているが、Abyssでの再現手順は確認できていない。

## 変更履歴

- 2026-12-22: 初回登録
