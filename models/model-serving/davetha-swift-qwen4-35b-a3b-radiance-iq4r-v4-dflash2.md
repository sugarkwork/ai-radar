---
name: "Swift-Qwen4-35B-A3B Radiance IQ4R-V4 + DFlash2"
genre: "model-serving"
url: "https://huggingface.co/davetha/Swift-Qwen4-35B-A3B-Radiance-IQ4R-V4-DFlash2"
model: "davetha/Swift-Qwen4-35B-A3B-Radiance-IQ4R-V4-DFlash2"
license: "apache-2.0"
downloads: 0
likes: 15
created: "2026-12-12"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "品質評価と速度はモデルカード作者による単一環境での報告で、独立実測ではない。手元の環境での再現性は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137051856857678142"]
fetched_at: "2026-12-27T18:04:48Z"
---

# Swift-Qwen4-35B-A3B Radiance IQ4R-V4 + DFlash2

## 出来ること

- Qwen4-35B-A3Bを基にしたRadiance用のIQ4R-V4量子化コンテナで、DFlash2 drafterを統合したモデル。カードにはStock版との差分、bf16を基準にしたKL評価、実行設定ファイルとDocker起動例が掲載されています。

## 目的・背景

- 作者はSwift版とStock版を比較し、変更されたテンソルに関する変換と量子化評価を説明しています。カード記載の評価値や速度は作者の報告であり、独立検証ではありません。

## 収録ファイル

- カード記載: `swift-qwen4-35b-a3b-iq4r-v4-df2.rad`（コンテナ）、`swift-qwen4-35b-iq4r-df2-tp1.radiance.yaml`（1枚カード向け設定）、`qwen4-35b-a3b-iq4r-v4.recipe` と `qwen4-35b-a3b-df2.recipe`（レシピ）。

## 実行条件

- カードではRadiance 2.5.0以降が必要で、2.6.0でテストしたと記載。掲載の起動例はDockerとAMD GPUデバイスを使う構成です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載の設定ファイルとコンテナを用意し、例にあるDocker起動コマンドでRadianceを起動します。パスやGPUデバイス権限などは実際の環境に合わせて設定してください。

## 変更履歴

- 2026-12-27: 初回登録
