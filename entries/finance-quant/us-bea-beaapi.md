---
name: "beaapi"
genre: "finance-quant"
url: "https://github.com/us-bea/beaapi"
repo: "us-bea/beaapi"
license: "CC0-1.0"
stars: 71
language: "Jupyter Notebook"
created: "2023-07-25"
updated: "2026-12-21"
forks: 15
open_issues: 10
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 977
archived: false
flags: ["unverified"]
risk_notes: "利用にはBEAへの登録とAPIキーが必要。READMEに記載された機能・手順は独立実測していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:44:49.156414+00:00"
---

# beaapi

## 出来ること

- 公式READMEでは、Pythonライブラリ `beaapi` を使ってBEA APIのデータセット一覧、データセットごとのパラメータと値、条件で絞り込んだパラメータ値を取得できる。また、一部メタデータをキーワード検索できる。READMEは `search_metadata()` が現状では国民経済計算などの全国データのみを検索すると説明している。

## 目的・背景

- BEAデータの取得と利用を容易にするPythonライブラリ。READMEは並行するRパッケージとして bea.R を案内している。

## 依存関係

- READMEの例ではインストールに `pip install beaapi` を使う。`.env` ファイルからAPIキーを読む例では `python-dotenv` を使用する。

## 実行条件

- Pythonから利用する。BEA APIキーが必要で、READMEによるとBEAに氏名とメールアドレスを提供して登録するとキーがメールで届く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install beaapi` でインストールする。
2. BEA APIキーを取得し、`beakey` に設定する。READMEは `.env` にキーを保存し、`python-dotenv` の `dotenv_values()` で読み込む方法も示している。
3. `import beaapi` の後、`beaapi.get_data_set_list(beakey)` でデータセット一覧を取得する。
4. 例として `beaapi.get_parameter_list(beakey, 'NIPA')` でNIPAのパラメータ一覧、`beaapi.get_parameter_values(beakey, 'NIPA', 'Frequency')` でFrequencyの値を取得できる。

## 変更履歴

- 2026-12-22: 初回登録
