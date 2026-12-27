---
name: "JevEmbed"
genre: "eval"
url: "https://github.com/HITsz-TMG/JevEmbed"
repo: "HITsz-TMG/JevEmbed"
license: "Apache-2.0"
stars: 84
language: "Python"
created: "2026-09-22"
updated: "2026-12-16"
forks: 8
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 26
size_kb: 2963
archived: false
flags: ["unverified"]
risk_notes: "READMEにある機能・対応モデルの記述は作者側の説明で、独立した実機検証は未確認。READMEはPython 3.10–3.12をテスト済みモデルスタック向けとしているが、環境別の再現性は未確認。日本語を含む入力言語の対応範囲もREADMEからは確定できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131743515868610744"]
fetched_at: "2026-12-27T09:18:26.229815+00:00"
---

# JevEmbed

## 出来ること

- READMEでは、Choice・Score・Noul判断向けのデータ合成、微調整、推論、ベンチマーク、対話型Playgroundを提供すると説明。CLI、Python API、HTTPサーバーから利用でき、対応モデルの設定例がある。Playgroundでは対応モデルで複数画像を扱う機能も記載されている。これらはREADME上の説明で、独立した動作確認は未実施。

## 目的・背景

- 埋め込みモデルを選択・採点・二択判断に利用するための一括ツールキットとして公開。READMEはChoice、Score、Noulのラベル付きデータを使う微調整・評価を案内している。

## 依存関係

- READMEはフルインストールにrequirements.txtと、モデル依存関係の制約を記したrequirements-models-tested.txtを案内。用途に応じてHTTP・server・localのextrasを選べる。パッケージの具体的な依存一覧や版はREADME本文だけでは列挙しない。

## 実行条件

- READMEはテスト済みモデルスタック向けにPython 3.10–3.12を指定。モデル重みは初回推論時に未キャッシュならダウンロードされると説明。Core importsと--explainはモデル重みやサービスなしで使えるとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで仮想環境を作成して有効化し、`python -m pip install -r requirements.txt`、続けて`python -m pip install -e . --no-deps`を実行する。単発推論例は`python -m jevembed --config configs/kalm-embedding-v2.5.yaml --input examples/official_choice_exchange.json`。READMEに示された手順であり、実行確認は未実施。

## 変更履歴

- 2026-12-27: 初回登録
