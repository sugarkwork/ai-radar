---
name: "Memvid"
genre: "rag"
url: "https://github.com/memvid/memvid"
repo: "memvid/memvid"
license: "Apache-2.0"
stars: 17565
language: "Rust"
created: "2025-05-27"
updated: "2026-07-14"
forks: 1463
open_issues: 46
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 30510
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131253643890340161"]
fetched_at: "2026-12-27T21:14:32.889011+00:00"
---

# Memvid

## 出来ること

- READMEによると、Memvidはデータ、埋め込み、検索構造、メタデータを単一ファイルにまとめるAI向けメモリシステムです。文書の追加と検索、過去のメモリ状態の参照、状態の巻き戻し・再生・分岐を機能として説明しています。READMEには、Rust、Node.js、Python向けのパッケージとCLIも案内されています。

## 目的・背景

- データベースやサーバー型ベクトルDBを使う構成の代わりに、単一ファイルから検索できる、永続的で持ち運び可能なAIエージェント向けメモリ層を目指すとREADMEに記載されています。検索精度や速度に関する数値はREADME上のベンチマーク主張であり、ここでは独立に検証していません。

## 依存関係

- Rustで利用する場合、README記載の要件はRust 1.85.0以上です。`lex`（Tantivyによる全文検索）、`vec`（HNSWとONNXによるローカル埋め込み検索）、`pdf_extract`、`clip`、`whisper`、`api_embed`などの機能フラグが案内されています。利用する機能に応じて有効化します。

## 実行条件

- READMEではRustクレートの追加方法と、`cargo build`、`cargo build --release`によるビルド手順を掲載しています。Node.js SDK、Python SDK、CLIも案内されていますが、それぞれの詳細な実行条件はこのREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustプロジェクトに`memvid-core = "2.0"`を追加します。READMEの例では`Memvid::create("knowledge.mv2")`でファイルを作成し、`put_bytes_with_options`で文書を追加、`commit()`後に`search(SearchRequest { query: "planning".into(), top_k: 10, snippet_chars: 200, ..Default::default() })`で検索します。機能フラグを使う場合はCargo依存関係に指定します。

## 変更履歴

- 2026-12-27: 初回登録
