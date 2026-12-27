---
name: "WPRS"
genre: "other"
url: "https://github.com/cullenwebber/wprs"
repo: "cullenwebber/wprs"
license: "unknown"
stars: 729
language: "Rust"
created: "2026-11-15"
updated: "2026-12-12"
forks: 81
open_issues: 18
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 53473
archived: false
flags: ["unverified"]
risk_notes: "API取得時点でライセンスはunknown。README中の機能・性能・互換性の説明は作者による記載で、独立検証は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131226215004737729"]
fetched_at: "2026-12-27T22:07:34.262749+00:00"
---

# WPRS

## 出来ること

- READMEによると、Rust製の単体バイナリでWordPress 7.2相当のコア機能、管理画面、ブロックエディター、メディアライブラリ、マルチサイト、REST APIなどを提供するとしています。SQLite、MySQL/MariaDB、PostgreSQL/Neonをストレージとして挙げ、12言語でWASMプラグイン・テーマを作成できると説明しています。これらはREADME記載の機能で、独立検証は未確認です。

## 目的・背景

- READMEは、PHPやPHP-FPMを使わずWordPress互換環境を単体バイナリで動かすプロジェクトと説明しています。PHP内部に直接依存する従来のプラグイン・テーマはネイティブ動作しない場合があり、WPRS組み込み機能、標準ブロックテーマ、またはWASM拡張を使う構成です。

## 依存関係

- 通常のビルドにはstable Rustが必要とREADMEに記載されています。既定のSQLite構成では別途データベースサーバーは不要。MySQL/MariaDB、PostgreSQL/Neon、各種メディアストレージも選択肢として記載されています。

## 実行条件

- READMEのQuick Startは、リポジトリをcloneし、`cargo build --release --locked -p wprs --bin wprs`でビルド、SQLite用設定例をコピーして`install`後に`serve`を実行する手順です。常駐HTTPサーバーとしての運用を想定し、PHP専用共有ホスティングでは動作しないと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/cullenwebber/wprs.git` → `cd wprs` → `cargo build --release --locked -p wprs --bin wprs` → `cp deploy/wprs.toml.sqlite.example wprs.toml` → `./target/release/wprs install --config wprs.toml --url [README記載の非公開URL省略] --title "My Site" --admin-user admin --admin-email you@example.test` → `./target/release/wprs serve --config wprs.toml --listen 127.0.0.1:8080`。READMEの案内URLは入力データ上で省略されているため掲載していません。

## 変更履歴

- 2026-12-27: 初回登録
