---
name: "SenseNova-Loop-9B 8GB向けGGUF量子化モデル"
genre: "model-serving"
url: "https://huggingface.co/drofn/SenseNova-Loop-9B-8GB-GGUF"
model: "drofn/SenseNova-Loop-9B-8GB-GGUF"
license: "apache-2.0"
downloads: 1456
likes: 5
created: "2026-11-17"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "ページ上で配布者が示す品質・速度・VRAM値は同人の記載で、独立検証ではない。測定はRTX 4060 8GB・Windows等の条件に限られ、他環境での結果は未確認。ページ記載では当該ファイルにパッチ適用済みllama.cppが必要で、標準llama.cpp、LM Studio、Ollamaは2026-11-19時点で読み込めなかった。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124021497278640131"]
fetched_at: "2026-12-26T10:03:31.817578+00:00"
---

# SenseNova-Loop-9B 8GB向けGGUF量子化モデル

## 出来ること

- SenseNova-Loop-9Bのテキスト専用GGUF量子化版を、8GB NVIDIA GPUでの長文脈推論向けに配布する。配布ページには128K、100K、32K-HQの各バリアントが掲載されている。画像入力とvision projectorは含まれない。

## 目的・背景

- 配布者は、テンソル群ごとの感度測定をもとにビット配分を調整し、長文脈での利用を狙った量子化として説明している。ページにはQ8_0を基準にしたKLD比較があるが、KLD等はタスク精度そのものを測るものではないと記載されている。

## 収録ファイル

- 主なモデルファイルはSenseNova-Loop-9B-8GB-128K.gguf（4.97 GB）、SenseNova-Loop-9B-8GB-100K.gguf（5.54 GB）、SenseNova-Loop-9B-8GB-32K-HQ.gguf（7.02 GB）。ほかに全量子化版共通のimportance matrix、量子化レシピ、変換修正パッチ、Apache-2.0ライセンス文書が掲載されている。

## 実行条件

- 配布ページの説明では、SenseNova-Loop対応のパッチ適用済みllama.cppフォークが必要。例示されたビルドはCUDA有効で、RTX 4060 8GB・Windowsの測定値が中心。コンテキスト上限はGPU空き容量や画面接続状況で変わるため、ページは起動時に調整する方法も示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの手順は、指定ブランチのllama.cppフォークを取得し、commit cd78d55に切り替えてCUDA有効でビルド、hf downloadで対象GGUFを取得し、llama-serverにモデルパス、GPUオフロード数、KV cache量子化、コンテキスト長などを指定して起動する流れ。具体的なコマンドは配布ページの「How to run」を参照。

## 変更履歴

- 2026-12-26: 初回登録
