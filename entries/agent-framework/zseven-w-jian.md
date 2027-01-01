---
name: "Jian · 简"
genre: "agent-framework"
url: "https://github.com/ZSeven-W/jian"
repo: "ZSeven-W/jian"
license: "MIT"
stars: 38
language: "Rust"
created: "2026-04-19"
updated: "2026-12-31"
forks: 12
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17050
archived: false
flags: ["unverified"]
risk_notes: "READMEは対象ツリーをworkspace 0.5.0とし、pre-releaseと記載しています。機能ごとに未実装・未テスト等の区分があるため、個別機能の対応状況はREADME記載のランタイム互換性表を確認してください。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/FiniYang/status/2138635337635434920"]
fetched_at: "2026-12-31T23:50:01.534594+00:00"
---

# Jian · 简

## 出来ること

- 単一の宣言的な.op文書から、対話可能でホットリロード対応のアプリを実行できます。READMEは、状態・レイアウト・イベント・機能宣言を.opに記述できること、対話ノードの操作をMCP stdioサーバー経由で公開できることを説明しています。

## 目的・背景

- Rust製のネイティブUIランタイムおよびアプリケーション基盤です。READMEでは、アプリを.op文書として配布し、デスクトップCLI、Web、WeChat Mini Program、モバイル埋め込み等のホストを挙げています。対象ツリーはworkspace 0.5.0、pre-releaseと記載されています。

## 依存関係

- READMEに記載された主要技術はwinit、wgpu、jian-text、taffy、rstarです。記載上、MCP機能はrmcp stdioを使い、MCP有効化はCLIのmcp featureを指定して実行します。

## 実行条件

- READMEのバッジはRust 1.90以上とmacOS、Linux、Windows、HarmonyOS PCを示しています。HarmonyOS PCのソースビルド例ではaarch64-unknown-linux-ohosターゲットを追加し、デバイスへインストールする場合はローカル署名プロファイルが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例では、状態・表示・イベントを含む.counter.opを用意し、`cargo run --locked -p jian -- dev counter.op`で開発ウィンドウを起動します。MCPを使う場合は`cargo run --locked -p jian --features mcp -- dev counter.op --mcp`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
