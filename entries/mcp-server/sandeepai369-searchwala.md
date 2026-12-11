---
name: "SearchWala"
genre: "mcp-server"
url: "https://github.com/SandeepAi369/SearchWala"
repo: "SandeepAi369/SearchWala"
license: "Apache-2.0"
stars: 55
language: "Rust"
created: "2026-03-24"
updated: "2026-12-11"
forks: 10
open_issues: 6
commits_30d: 41
commit_cadence: "daily"
commits_90d: 65
size_kb: 7435
archived: false
flags: ["unverified"]
risk_notes: "投稿記載のv8.4.0、21MB、SearXNG JSON互換モード、wreq TLSスタック統合および8,600行削減は、添付READMEでは確認できない。READMEの説明と手順は実機で未検証。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/Sandeep_3_6_9/status/2131326546929758535"]
fetched_at: "2026-12-11T11:23:44.498946+00:00"
---

# SearchWala

## 出来ること

- READMEはSearchWalaをRust製のメタ検索、ウェブページ抽出、MCPサーバーとして説明している。複数エンジンの検索結果をまとめ、ページを読み、引用付き回答を作る機能を記載。README記載ではMCPをClaude、Cursor、VS Code、Antigravity、Gemini CLI、Codexに接続でき、APIキー不要で使える検索機能もある。

## 目的・背景

- READMEは、複数の独立した検索インデックスの一致による順位付け、出典を確認できる回答、ローカル保存のチャットを特徴として挙げている。これらはREADMEに記載された説明であり、独立した実測結果ではない。

## 依存関係

- READMEのMCPサーバー説明では、`searchwala mcp`を「zero-dependency stdio MCP server」としている。一方、音声読み上げのオンライン音声にはedge-ttsを使い、`pip install edge-tts`の手順を示している。

## 実行条件

- READMEにはmacOS・Linux向けHomebrew、cargo-binstall、crates.ioからの導入、ソースビルド、Dockerの手順がある。Docker例は7860番ポートを公開する。各環境での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソースビルド手順：`git clone https://github.com/SandeepAi369/SearchWala && cd SearchWala`、`cargo build --release`を実行し、`./target/release/searchwala`で起動する。MCPサーバーとして起動する場合は`searchwala mcp`。

## 変更履歴

- 2026-12-11: 初回登録
