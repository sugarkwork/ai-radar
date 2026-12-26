---
name: "GX Core (Great Expectations)"
genre: "eval"
url: "https://github.com/fivetran/great_expectations"
repo: "fivetran/great_expectations"
stars: 12010
forks: 1904
open_issues: 78
size_kb: 256075
language: "Python"
created: "2017-09-11"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 76
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136615978356117956"]
fetched_at: "2026-12-26T15:18:01.902379+00:00"
---

# GX Core (Great Expectations)

## 出来ること

- データ品質テストを定義するExpectationsを使い、検証結果のドキュメントを自動生成できます。

## 目的・背景

- READMEでは、データ品質テストをチーム間で共有する言語としてExpectationsを説明し、データに関する組織知識の記録にも役立つとしています。

## 依存関係

- Pythonパッケージ `great_expectations`。

## 実行条件

- README記載のサポート対象はPython 3.10〜3.14です。Python 3.15以降は `GX_PYTHON_EXPERIMENTAL` 環境変数を設定した場合に実験的サポートとなります。仮想環境内への導入を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python仮想環境の空の作業ディレクトリで `pip install great_expectations` を実行し、Pythonから `import great_expectations as gx`、`context = gx.get_context()` としてData Contextを作成します。

## 変更履歴

- 2026-12-26: 初回登録
