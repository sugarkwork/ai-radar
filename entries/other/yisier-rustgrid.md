---
name: "RustGrid"
genre: "other"
url: "https://github.com/yisier/rustgrid"
repo: "yisier/rustgrid"
license: "Apache-2.0"
stars: 1087
language: "Rust"
created: "2026-09-11"
updated: "2026-12-28"
forks: 110
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29025
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TiagerBao/status/2130531619366896047"]
fetched_at: "2026-12-28T18:58:06.140772+00:00"
---

# RustGrid

## 出来ること

- Rust + GPUI製のデータベース管理GUI。READMEではMySQL、MariaDB、SQLite/SQLCipher、SQL Server、PostgreSQL、Oracle、ClickHouse、Redis、MongoDBをサポートし、StarRocksはMySQL互換モード、DB2などはODBC経由と説明されています。SQLエディターの補完、テーブル編集、インポート・エクスポート、データベース間同期、バックアップ・復元、SSH等のトンネル機能も記載されています。

## 目的・背景

- READMEはNavicat風の操作体系を持つ、Windows・macOS・Linux向けのネイティブデータベース管理ツールと説明しています。README上の記載ではGPU描画のGPUIを使い、WebViewを使わない構成です。

## 依存関係

- ソースからのビルドにはRust stable（edition 2024）が必要です。READMEにはツールチェーンがrust-toolchain.tomlで固定されているとあります。Windowsではsqlxのring向けにリンカーとCコンパイラーが必要で、MSVC Build ToolsまたはGNUツールチェーンを使う手順が記載されています。

## 実行条件

- README記載の対応OSはWindows、macOS、Linuxです。各OS向けのポータブルアーカイブをGitHub Releasesまたは公式サイトから入手する方法と、Cargoでソースから起動する方法が案内されています。

対応言語: UI言語としてEnglish、简体中文、繁體中文、日本語、한국어、РусскийをREADMEに記載。（出典: https://github.com/yisier/rustgrid）
日本語対応: UI言語に日本語を含むとREADMEに記載。SQLやデータベース内容の自然言語処理機能を意味するものではありません。（出典: https://github.com/yisier/rustgrid）

## 最短手順

- Rust stableを用意し、`git clone https://github.com/yisier/rustgrid.git`、`cd rustgrid`、`cargo run -p rustgrid-app`を実行します。READMEでは生成される実行ファイル名を`RustGrid`としています。

## 変更履歴

- 2026-12-28: 初回登録
