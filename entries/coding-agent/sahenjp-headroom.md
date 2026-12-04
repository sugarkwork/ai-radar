---
name: "headroom (Rust port)"
genre: "coding-agent"
url: "https://github.com/sahenjp/headroom"
repo: "sahenjp/headroom"
license: "MIT"
stars: 3
language: "Rust"
created: "2026-11-05"
updated: "2026-11-21"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 231
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/tamanekokoro/status/2126488994552934819"]
fetched_at: "2026-11-28T09:33:36.869430+00:00"
---

# headroom (Rust port)

## 出来ること

- LLMアプリケーション向けに、JSON配列やログ、差分、HTMLなどの圧縮、ローカルプロキシ、CCRストア、節約額台帳、メモリ機能、MCPサーバー、CLIを提供するとREADMEに記載されています。プロキシはAnthropicおよびOpenAI系のエンドポイントを扱い、大きなツール出力を圧縮し、SSE応答は変更せず通す設計とされています。

## 目的・背景

- headroom-aiのRust移植版として説明されています。READMEでは、Python版の圧縮変換、ローカル最適化プロキシ、CCRストア、節約額台帳、メモリ機能、MCPサーバー、CLIをRustで再実装したとしています。

## 依存関係

- READMEに記載された構成要素は、プロキシのaxum、CCRストアとメモリDBのSQLite、メモリ検索のFTS5です。ビルドにはRustのCargoを使用します。READMEは、Kompress、trafilatura、litellm、同梱ツールバイナリに関するRust版の置き換えも説明しています。

## 実行条件

- README記載のビルド手順は `cargo build --release` です。プロキシの既定待受先は `127.0.0.1:8787`。CCRストア、節約額台帳、メモリDBはそれぞれ `~/.headroom/ccr_store.db`、`~/.headroom/savings_events.jsonl`、`~/.headroom/memory.db` に保存するとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `cargo build --release` でビルドし、`headroom proxy` でプロキシを起動します。ヘルスチェックは `headroom doctor`、節約額レポートは `headroom savings`、MCPサーバーは `headroom mcp` で利用する手順です。

## 変更履歴

- 2026-12-04: 初回登録
