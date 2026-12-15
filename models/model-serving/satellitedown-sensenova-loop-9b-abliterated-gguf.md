---
name: "SenseNova-Loop-9B-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/satellitedown/SenseNova-Loop-9B-abliterated-GGUF"
model: "satellitedown/SenseNova-Loop-9B-abliterated-GGUF"
license: "apache-2.0"
downloads: 29570
likes: 16
created: "2026-11-18"
updated: "2026-11-21"
flags: ["unverified"]
risk_notes: "投稿の「58/83」は派生元のフル精度版の結果であり、対象GGUFの4-bit版・thinking onについては配布者が60/83と報告している。いずれも独立検証ではない。投稿の「10k downloads」は投稿時点の主張として扱う。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/nahid_pro09/status/2124549125698195783"]
fetched_at: "2026-12-15T08:44:44Z"
---

# SenseNova-Loop-9B-abliterated-GGUF

## 出来ること

- SenseNova-Loop-9Bを基に拒否応答を減らすよう編集したGGUFモデル。配布者は83件の未見の有害要求に対し、4-bit版・thinking onで60件を実行したと報告している。これは配布者による評価で、独立検証済みの性能を示すものではない。テキスト専用でvision towerは含まれない。

## 目的・背景

- 配布者は、拒否表現が消えるかではなく、有害要求を実行するかを基準に編集モデルを評価したと説明している。モデルカードに元モデルとの評価表と変換・実行条件が掲載されている。

## 収録ファイル

- Q4_K_M（5.64 GB）とQ6_K（7.38 GB）のGGUFを配布。各量子化には、SenseNova側のllama.cpp対応向け`-upstream-`版と、SenseNova Loop fork向けの版がある。重みは同一と説明されるが、ビルドが異なり、相互に読み込めない。

## 実行条件

- 通常版ファイルは、モデルカード記載のSenseNova Loop forkの指定commitと、同リポジトリの19個のパッチを適用したビルドが必要。`-upstream-`版はSenseNovaのllama.cpp対応を含むビルド向けで、モデルカード記載時点では対応PRがopenとされる。必要メモリは実行環境やコンテキスト長等に依存する。

対応言語: 自然言語の対応範囲は不明。Hugging FaceのタグにEnglishとChineseがあるが、タグだけでは入出力対応言語を確定できない。（出典: https://huggingface.co/satellitedown/SenseNova-Loop-9B-abliterated-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはllama.cpp、Ollama、Docker等の起動例がある。例：`ollama run hf.co/satellitedown/SenseNova-Loop-9B-abliterated-GGUF:Q4_K_M`。fork向けファイルには別途指定forkとパッチの手順が記載されている。手順の実行・再現性は独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録
