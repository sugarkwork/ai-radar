---
name: "Inkling 2 Mini for Basalt"
genre: "model-serving"
url: "https://huggingface.co/jesdga/Inkling-2-Mini-Basalt"
model: "jesdga/Inkling-2-Mini-Basalt"
license: "apache-2.0"
downloads: 257989
likes: 113
created: "2026-11-21"
updated: "2026-12-18"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2124270198870204429"]
fetched_at: "2026-12-26T17:01:55Z"
---

# Inkling 2 Mini for Basalt

## 出来ること

- Thinking Machines LabのInkling 2 MiniをBasaltで動かすための自己完結型パック。重み、画像エンコーダー、トークナイザー、チャットテンプレート、DSpark drafterを含み、画像入力、ツール呼び出し、reasoning effortに対応すると配布者が説明。最大1,048,576トークンのコンテキスト設定も記載されている。

## 目的・背景

- NVIDIA Blackwell GPU向けローカル推論エンジンBasaltでInkling 2 Miniを利用するため、公式リリースから変換・再梱包したモデル。Thinking Machines Labの公式リリースではなく、配布者によるパック。

## 収録ファイル

- `Inkling-2-Mini-NVFP4-MX8.basalt`（19.6 GB）。層0〜19のMoE専門家重みはリリース由来のNVFP4、層20〜23はMXFP8。注意機構などの投影はQ8_0、画像エンコーダーとDSpark drafterはBF16と記載。SHA-256: `28ec70723feaa037942a02f55b9d5e898276f3e62a3b1fa083745f932a041b99`。

## 実行条件

- Basalt 0.5.6以降、NVIDIA Blackwell GPU（sm_120）。配布者のベンチマーク条件はRTX 5090、400 W、単一ストリーム、全専門家をGPUに配置、`basalt-bench`のseed付き2回実行。長文脈では必要に応じて未使用頻度の低い専門家をシステムRAMへ移すと説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- BasaltをREADMEの手順でビルド後、`hf download jesdga/Inkling-2-Mini-Basalt Inkling-2-Mini-NVFP4-MX8.basalt --local-dir models`で取得し、`bin/basalt serve models/Inkling-2-Mini-NVFP4-MX8.basalt --vision dynamic`で起動する手順がモデルカードにある。長いコンテキストには`--max-context N`を追加。

## 変更履歴

- 2026-12-26: 初回登録
