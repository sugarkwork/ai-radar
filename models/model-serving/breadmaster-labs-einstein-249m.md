---
name: "Einstein-249M"
genre: "model-serving"
url: "https://huggingface.co/breadmaster-labs/Einstein-249M"
model: "breadmaster-labs/Einstein-249M"
license: "apache-2.0"
downloads: 87
likes: 1
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "評価値と学習条件は作者の公開資料に記載された報告で、独立した再測定は未実施。モデルカードは事実の信頼性が低く、英語を主に扱うと説明している。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131744881227989059"]
fetched_at: "2026-12-27T08:46:45.728737+00:00"
---

# Einstein-249M

## 出来ること

- 249Mパラメータのベース言語モデル。文章の続きを生成でき、作者は小規模モデルの学習を調べるための参照例やファインチューニングの出発点として紹介している。モデル独自の構造のためTransformersでは読み込めず、付属のPythonコードを使う。

## 目的・背景

- Breadmaster Labsによる研究プロジェクト。作者は、KaggleとGoogle Colabの無償T4 GPUでどの程度の言語モデルを学習できるか、また小規模時のアーキテクチャ変更が有効かを調べる目的で、トークナイザ、モデル構造、学習コードを自作したと説明している。

## 収録ファイル

- Safetensors形式のモデル重みと、実行に必要なbm/以下のコードを含む。公式GitHubには学習・評価コード、依存一覧、結果記録、技術レポート、学習ガイドも掲載されている。

## 実行条件

- Python 3.10以降。GPUは推奨されるが必須ではない。モデルカードの推論例はPyTorchとリポジトリ付属コードを利用する。重みはfp32で0.99 GB、コンテキスト長は1,024トークン。

対応言語: モデルカードは英語を主な対応言語として説明している。他言語の対応範囲は明示されていない。（出典: https://huggingface.co/breadmaster-labs/Einstein-249M）
日本語対応: 日本語対応はモデルカードで明示されていない。作者は「英語を主に扱う」と説明しており、日本語での実用性は不明。（出典: https://huggingface.co/breadmaster-labs/Einstein-249M）

## 使い方

- モデルカードの案内に沿って huggingface_hub をインストールし、`hf download breadmaster-labs/Einstein-249M --local-dir Einstein-249M` で取得する。ディレクトリ内で `pip install -r requirements.txt` を実行し、付属の `bm.generate.load_for_generation` と `stream` を使って文章を生成する。モデルカードにPythonコード例がある。

## 変更履歴

- 2026-12-27: 初回登録
