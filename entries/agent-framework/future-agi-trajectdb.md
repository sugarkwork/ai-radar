---
name: "TrajectDB"
genre: "agent-framework"
url: "https://github.com/future-agi/trajectdb"
repo: "future-agi/trajectdb"
license: "Apache-2.0"
stars: 77
language: "Rust"
created: "2026-12-14"
updated: "2026-12-24"
forks: 11
open_issues: 19
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 54245
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/leiysky/status/2135996007746044254"]
fetched_at: "2026-12-24T07:22:00.940498+00:00"
---

# TrajectDB

## 出来ること

- READMEでは、エージェントの軌跡パターン照合、トレースのツリー表示や再生、BM25とベクトル検索の融合、Parquet/Icebergとの結合などをATQLの機能として説明している。例では `WHERE s.TRAJECTORY 'AGENT -> TOOL(ERROR) >> LLM'` や `SHOW TREE`、`REPLAY`、`RRF(...)` を示す。これらはREADME上の説明であり、ここでは独立に動作確認していない。

## 目的・背景

- READMEは、AIアプリケーションやエージェント基盤でトレース分析、ログ検索、ベクトル検索、データ連携などに複数システムを組み合わせる状況を挙げ、TrajectDBがATQLを通じてそれらのワークロードをまとめる設計だと説明している。

## 依存関係

- READMEの抜粋から、必須の外部依存関係は確認できない。

## 実行条件

- READMEには、Linux amd64/arm64・macOS arm64向けの事前ビルドバイナリ、Homebrew、Docker、ソースからのCargoビルドの導入例がある。認証未設定時はローカルの呼び出し元に管理者権限があるため、ポートを公開する前に認証を有効化するようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart例では、`cargo build --locked --release --bin trajectdb` でビルドし、一時ディレクトリをデータ領域として `trajectdb serve --data ... --bind 127.0.0.1:4318` などの引数で起動する。例では認証未設定時の管理者アクセスにも注意を促している。

## 変更履歴

- 2026-12-24: 初回登録
