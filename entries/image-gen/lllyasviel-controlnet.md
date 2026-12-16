---
name: "ControlNet"
genre: "image-gen"
url: "https://github.com/lllyasviel/ControlNet"
repo: "lllyasviel/ControlNet"
license: "Apache-2.0"
stars: 34180
language: "Python"
created: "2023-02-01"
updated: "2024-02-25"
forks: 3006
open_issues: 462
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 125281
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:04:04.944872+00:00"
---

# ControlNet

## 出来ること

- 公式READMEはControlNetを、拡散モデルに追加条件を与えて制御するニューラルネットワーク構造として説明しています。Stable Diffusion 1.5向けの例として、Cannyエッジ、直線、HED境界、スクリブル、人物ポーズ、セマンティックセグメンテーション、深度、法線マップなどを入力条件にしたGradioアプリを掲載しています。これらはREADMEに記載された機能・例であり、独立した性能評価ではありません。

## 目的・背景

- READMEの説明では、元のネットワークブロックを「locked」と「trainable」のコピーに分け、trainable側で条件を学習させつつ、locked側で元モデルを保持する設計です。作者は、小規模な画像ペアでの学習時に本番向け拡散モデルを損なわないことや、小規模環境・個人デバイスでの学習を可能にすることを説明しています。これらの効果はREADMEにある作者の説明です。

## 依存関係

- READMEの手順では、`environment.yaml` からconda環境を作成します。また、Hugging Face上のControlNetモデルと検出器の重みが必要で、READMEはSDモデルを `ControlNet/models` に、検出器を `ControlNet/annotator/ckpts` に置くよう案内しています。例としてHED、Midas、Openposeなどの重みを挙げています。

## 実行条件

- README掲載のアプリ例はStable Diffusion 1.5を使用します。8GB GPUを使う場合、またはより大きなバッチサイズを使いたい場合は、READMEが案内するlow VRAMモードを参照するよう記載されています。対応OS、最低GPU要件、必要なVRAMの詳細は、確認したREADME本文には明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリ内で `conda env create -f environment.yaml`、続けて `conda activate control` を実行します。公式Hugging Faceページから必要なモデルと検出器の重みを取得し、SDモデルを `ControlNet/models`、検出器を `ControlNet/annotator/ckpts` に配置します。Cannyの例は `python gradio_canny2image.py` で起動します。READMEには他の条件制御方式についても個別のGradio起動スクリプトが掲載されています。

## 変更履歴

- 2026-12-16: 初回登録
