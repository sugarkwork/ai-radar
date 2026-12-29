---
name: "Stratum"
genre: "coding-agent"
url: "https://github.com/foxn2000/stratum"
repo: "foxn2000/stratum"
stars: 38
forks: 1
open_issues: 0
size_kb: 1920
language: "Rust"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "AGPL-3.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/studio_yebisu/status/2137830783683527068"]
fetched_at: "2026-12-29T16:21:02.930713+00:00"
---

# Stratum

## 出来ること

- Codex、Claude Codeなど6種類のコーディングエージェントのローカルログを対象に、軌跡の閲覧、検索、実行中の監視、エージェント間の系譜表示、セッション群の分析を行うとREADMEは説明している。Hugging Face互換データセットのインポートと、秘密情報・ホームパスを既定でマスキングするJSONLエクスポートにも対応する。

## 目的・背景

- 複数のコーディングエージェントにまたがる実行履歴を、ローカルのデスクトップアプリで調査するためのツール。READMEによると、ログはSQLite WALデータベースに索引付けされ、FTS5で全文検索できる。

## 依存関係

- ソースからの開発実行には、安定版Rust、Node.js、pnpm、各OS向けのTauri v2ネイティブ前提条件が必要。WindowsではC++開発用Visual Studio Build Tools、Windows SDK、WebView2 Runtimeが必要。

## 実行条件

- READMEはmacOS、Windows 10/11、Linuxでのネイティブ実行を案内している。ローカルのSQLite索引にはセッションのプロンプト、ツール出力、インポートしたデータセットが保存されるため、機微なローカルデータとして扱う必要がある。

対応言語: 軌跡の要約とWeb Speech APIによる読み上げは英語と日本語に対応するとREADMEに記載されている。（出典: https://github.com/foxn2000/stratum）
日本語対応: 軌跡の要約とWeb Speech APIによる読み上げについて、日本語対応が明記されている。（出典: https://github.com/foxn2000/stratum）

## 最短手順

- READMEの開発実行手順では、前提条件を導入したうえでリポジトリのルートから `pnpm --dir ui install --frozen-lockfile`、続いて `pnpm --dir ui dev` を実行する。実際のローカルログを扱うデスクトップアプリは、開発サーバーを動かしたまま別のターミナルで `cargo run --manifest-path src-tauri/Cargo.toml` を実行する。

## 変更履歴

- 2026-12-29: 初回登録
