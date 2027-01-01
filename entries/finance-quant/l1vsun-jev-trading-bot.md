---
name: "Jev Trading Bot"
genre: "finance-quant"
url: "https://github.com/L1vsun/JEV-Trading-BOT"
repo: "L1vsun/JEV-Trading-BOT"
license: "MIT"
stars: 4
language: "Python"
created: "2026-09-26"
updated: "2026-09-26"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 597
archived: false
flags: ["unverified"]
risk_notes: "READMEの「取引所接続はなく、予定もない」という説明に従い、実取引機能は確認できません。Jev利用時の料金説明はREADME記載の単価に基づく作者の試算で、公式料金表との照合はしていません。実市場での性能・利益は未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/thegreatest_sv/status/2126020914869334173"]
fetched_at: "2027-01-01T01:54:51.429534+00:00"
---

# Jev Trading Bot

## 出来ること

- 板スナップショットと約定量から注文フロー指標を計算し、市場状態を構造化してJevへ12個の質問を1回の並列呼び出しで送ります。回答の合成スコア、信頼度ゲート、3つのaction回答の一致条件を使う判断処理と、シミュレーション、CSVバックテスト、ペーパーループを備えます。READMEはシミュレーション結果について、隠れた公正価値を含む合成市場での結果であり、実市場については何も示さないと説明しています。

## 目的・背景

- READMEによると、計算はコードで行いJevには判断をさせる分担で、数値を意味のあるカテゴリに変換して質問へ渡します。リポジトリは研究・教育用とされ、金融助言ではないと明記されています。

## 依存関係

- READMEのQuick startではPython仮想環境を作成し、`pip install -e ".[dev]"`でインストールします。Jevを使う場合は`TYPESAFE_API_KEY`が必要です。キーなしではJevではないオフライン代理モデルを使用します。

## 実行条件

- README記載の実行例はPythonとシェル環境を前提とします。Jev連携にはTypeSafe APIキーが必要で、APIキーなしでも代理モデルによるデモ等を実行できます。OS別の対応状況やPythonの必要バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone <this repo>`で取得し、リポジトリ内で仮想環境を作成・有効化して`pip install -e ".[dev]"`を実行します。`jev-bot demo`で6時間分のシミュレーションとリプレイHTMLを生成できます。Jevを使うには`TYPESAFE_API_KEY`を設定し、例として`jev-bot --model jev-latest --cache runs/jev.jsonl demo`を実行します。CSVバックテストは`t, bid, ask, bid_sz0, ask_sz0`と約定量列を持つCSVを指定して`jev-bot backtest --csv your.csv`で実行します。

## 変更履歴

- 2027-01-01: 初回登録
