---
name: "jsonschema"
genre: "other"
url: "https://github.com/python-jsonschema/jsonschema"
repo: "python-jsonschema/jsonschema"
license: "MIT"
stars: 5021
language: "Python"
created: "2011-12-30"
updated: "2026-12-28"
forks: 778
open_issues: 65
commits_30d: 22
commit_cadence: "daily"
commits_90d: 56
size_kb: 4038
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/okapi_fukugyo/status/2137536695335809504"]
fetched_at: "2026-12-29T02:17:42.157515+00:00"
---

# jsonschema

## 出来ること

- Python向けのJSON Schema実装。READMEではDraft 2020-12、2019-09、7、6、4、3への対応、すべての検証エラーを順次取得するlazy validation、失敗したプロパティや項目を調べる機能を説明している。

## 目的・背景

- JSONデータが指定したJSON Schemaに適合するかをPythonから検証する。READMEには、検証に失敗した例ではValidationErrorが発生する実行例がある。

## 依存関係

- READMEではformatおよびformat-nongplの追加依存関係を含めるextrasを案内している。extrasを導入しただけではformat検証は有効にならず、別途format検証の設定が必要と説明されている。

## 実行条件

- PyPIからpipでインストールする手順がREADMEに記載されている。READMEは対応Python版の具体的な一覧を示しておらず、ここでは特定のPython版を断定しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は `pip install jsonschema`。Pythonコードでは `from jsonschema import validate` として、`validate(instance=..., schema=...)` に検証対象とスキーマを渡す。

## 変更履歴

- 2026-12-29: 初回登録
