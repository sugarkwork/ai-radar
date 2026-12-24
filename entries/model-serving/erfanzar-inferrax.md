---
name: "Inferrax"
genre: "model-serving"
url: "https://github.com/erfanzar/inferrax"
repo: "erfanzar/inferrax"
license: "MIT"
stars: 412
language: "Rust"
created: "2026-12-22"
updated: "2026-12-23"
forks: 18
open_issues: 9
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 7489
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2135863011151888427"]
fetched_at: "2026-12-24T04:28:29.105237+00:00"
---

# Inferrax

## 出来ること

- Apple Silicon上でMLX SafeTensorsチェックポイントを読み込む推論専用LLMエンジン。READMEはOpenAI／Anthropic互換のHTTP/SSEサーバー、チャット、生成、モデル検査、ベンチマーク用CLIを説明しています。README記載のベンチマークでは、Mistral 5 95B-A7BをMTP併用で動かした場合、エキスパートキャッシュ上限に応じてウォーム時25.5〜160.1 tok/s、ピーク物理メモリ16.08〜24.95 GiBと報告されています。これらはリポジトリ作者による測定値です。

## 目的・背景

- READMEによると、選択的なエキスパート常駐と読み込みの並列化で、MoEモデル全体をユニファイドメモリに載せずに推論することを狙っています。READMEはM5 Max上の比較結果と再現用資料を案内しています。

## 依存関係

- RustとMetalを使います。READMEはPython、MLXランタイム、llama.cppなしでSafeTensorsチェックポイントを直接読むと説明しています。ビルド例は `cargo build --release --locked` です。

## 実行条件

- Apple Silicon搭載macOS専用です。READMEではM5でMetal 4.1 NAXカーネルが有効になり、Metal 3以降ではフォールバックすると説明しています。ベンチマーク表の環境はM5 Max、64 GiBユニファイドメモリ、macOS 27.3、Metal 4.1です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リリースビルド後に `./target/release/inferrax serve /path/to/Mistral-Large-5-95B-A7B --quant mxfp4 --expert-cache-mib 19456 --max-model-len 131072 --cc 4 --port 8085` でサーバーを起動します。モデルチェックポイントのパスや設定値は環境に合わせて指定します。

## 変更履歴

- 2026-12-24: 初回登録
