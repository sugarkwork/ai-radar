---
name: "RushDB"
genre: "rag"
url: "https://github.com/rush-db/rushdb"
repo: "rush-db/rushdb"
license: "Apache-2.0"
stars: 393
language: "Rust"
created: "2024-12-15"
updated: "2026-12-21"
forks: 39
open_issues: 27
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 183941
archived: false
flags: ["unverified"]
risk_notes: "提示されたREADMEではエンジンURLが「[nonpublic URL omitted]」に置き換えられているため、記載されたPythonおよびTypeScript例の接続設定は、この資料だけでは完全に再現できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/THEROARINGSIGGY/status/2122329689326776468"]
fetched_at: "2026-12-22T02:26:54.226082+00:00"
---

# RushDB

## 出来ること

- READMEは、JSONなどのデータを型付きレコードとして保存し、グラフ関係検索、ベクトル・全文検索、集計を同じレコード上で行えるデータベースと説明している。また、HTTP、PostgreSQL wire protocol、Bolt、gRPC、MCP経由で接続できるとしている。これらはREADMEの機能説明であり、ここでは独立に動作確認していない。

## 目的・背景

- READMEによると、書き込み時にラベル、フィールド、型、値のカタログを更新し、エージェントが実在するフィールドを参照してクエリを作れるようにすることを目指している。

## 依存関係

- READMEの例では、ローカルエンジン、Python利用時の`pip install rushdb`、またはTypeScript利用時の`npm install @rushdb/javascript-sdk`を使う。MCPサーバーとエージェントスキルを利用するセットアップ例も掲載されている。

## 実行条件

- README記載の手順は、シェルからインストーラーを実行して`rushdb up`でローカル起動する構成。エンジンURLは提示されたREADME本文で省略されており、SDK接続例の完全な再現に必要な値は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`curl -fsSL https://rushdb.com/install.sh | sh`を実行し、必要なら`$HOME/.rushdb/bin`をPATHに追加する。作業ディレクトリで`rushdb up`を起動し、別のターミナルで`pip install rushdb`を実行する。Pythonから`RushDB("local-token", direct=True, engine_url=...)`を初期化し、`records.import_json`でデータを取り込み、`records.find`で検索・集計し、`ai.get_schema_markdown()`でスキーマを取得する例がREADMEにある。接続先URLは提示資料で省略されている。

## 変更履歴

- 2026-12-22: 初回登録
