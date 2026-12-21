---
name: "Muse Glimmer 1.5 30B for Basalt (NVFP4)"
genre: "model-serving"
url: "https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt"
model: "jesdga/Muse-Glimmer-1.5-Basalt"
license: "apache-2.0"
downloads: 67770
likes: 118
created: "2026-12-19"
updated: "2026-12-19"
flags: []
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2134573905822241129"]
fetched_at: "2026-12-21T04:09:37.279343+00:00"
---

# Muse Glimmer 1.5 30B for Basalt (NVFP4)

## 出来ること

- MetaのMuse Glimmer 1.5 30BをBasaltでローカル推論するためのモデルファイル。Basalt側のモデルガイドによると、テキスト・画像・動画入力とMetaのDFlash 2 drafterを扱う。これらは配布者およびBasalt作者の説明であり、本確認では実機動作を検証していない。

## 目的・背景

- Metaが公開したNVFP4チェックポイントと対応するDFlash 2 drafterを、Basaltで読み込める単一の`.basalt`ファイルにまとめたモデル。モデルカードは全重みをMeta配布物から丸め直さず格納したと説明し、変換器が2,931テンソルを照合するとしている。

## 収録ファイル

- モデルカード記載の配布ファイルは`Muse-Glimmer-1.5-30B-NVFP4.basalt`（19.3 GB / 17.98 GiB）。SHA-256: `81e22de281e86879333edc91f5a0b1c9e0bbd98c58f9a6da013921260cab385e`。重みに加え、tokenizer、chat format、vision tower、DFlash 2 drafterを含むと配布者が説明している。

## 実行条件

- Basalt 0.10.0以降が必要。Basalt v0.10.0 READMEによると、NVIDIA Blackwell GPU（compute capability 12.0。DGX Spark等のGB10は12.1）、NVIDIA R580以降のドライバー、CUDA 13 toolkitまたはcuBLASが必要。Linux x86-64（AVX2）またはWindows 10 1903以降 x64、Arm64の条件は機器別にREADMEを参照。十分なシステムRAMも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Basalt v0.10.0モデルガイドに記載された変換手順（Hugging Face CLIで両チェックポイントを取得後、Basaltソースツリーで実行）：

```sh
hf download meta-models/Muse-Glimmer-1.5-30B-NVFP4 --local-dir Muse-Glimmer-1.5-30B-NVFP4
hf download meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant --local-dir Muse-Glimmer-1.5-30B-NVFP4-assistant
python3 tools/convert/convert.py --checkpoint Muse-Glimmer-1.5-30B-NVFP4 --drafter Muse-Glimmer-1.5-30B-NVFP4-assistant --out Muse-Glimmer-1.5-30B-NVFP4.basalt
```

変換済みモデルを使う場合は`basalt serve Muse-Glimmer-1.5-30B-NVFP4.basalt`。画像・動画を使う場合は`--vision dynamic`を付ける。最大コンテキスト等の実行オプションはBasaltのモデルガイドを参照。上記手順は文書に掲載されたもので、ここでは実行確認していない。

## 変更履歴

- 2026-12-21: 初回登録
