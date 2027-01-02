---
name: "Faker"
genre: "other"
url: "https://github.com/joke2k/faker"
repo: "joke2k/faker"
license: "MIT"
stars: 19575
language: "Python"
created: "2012-11-12"
updated: "2026-12-17"
forks: 2236
open_issues: 155
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 12585
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2130209767423377776"]
fetched_at: "2027-01-02T05:22:29.754005+00:00"
---

# Faker

## 出来ること

- 名前・住所・文章などの疑似データを生成できる。ロケールを指定した生成、pytest fixture、CLIからの出力にも対応する。

## 目的・背景

- データベースの初期データ作成、XML文書の生成、永続化層の負荷テスト用データ、実サービス由来データの匿名化を用途としてREADMEが挙げている。

## 依存関係

- READMEには依存パッケージの一覧や詳細な依存条件の記載なし。

## 実行条件

- README記載の現行互換条件はPython 3.10以上。READMEには旧バージョンごとの最低Pythonバージョンも記載されている。

対応言語: 生成データのロケールとしてREADMEの例にit_IT、en_US、ja_JPがある。CLIのロケール一覧は省略形で記載され、全対応ロケールの確認にはREADMEが案内するソースコード参照が必要。（出典: https://github.com/joke2k/faker）
日本語対応: 日本語ロケールja_JPを複数ロケール指定に含める例がREADMEにある。（出典: https://github.com/joke2k/faker）

## 最短手順

- `pip install Faker`でインストールし、`from faker import Faker`、`fake = Faker()`として初期化する。`fake.name()`、`fake.address()`、`fake.text()`などでデータを生成できる。ロケール指定例は`Faker('it_IT')`。

## 変更履歴

- 2027-01-02: 初回登録
