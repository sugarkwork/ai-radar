---
name: "pixelart.studio Engine"
genre: "coding-agent"
url: "https://github.com/LegoFighter/pixelart-studio-engine"
repo: "LegoFighter/pixelart-studio-engine"
license: "Unlicense"
stars: 151
language: "Rust"
created: "2026-12-25"
updated: "2026-12-26"
forks: 14
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 10262
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はウェブ版をアカウント制限なしと述べているが、READMEではオンラインエディタに無料アカウントが必要と説明している。 READMEではmacOS向けビルドスクリプトは未実行とされている。オンラインエディタは無料アカウントが必要で、デスクトップアプリはアカウント不要。READMEはプロジェクトが若く、一部機能が未動作の場合があるとも説明している。投稿の「ウェブ版もアカウント制限なし」という主張はREADMEの記載と異なる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/BeyondTheBoxCN/status/2137020656885682645"]
fetched_at: "2026-12-27T07:40:37.995146+00:00"
---

# pixelart.studio Engine

## 出来ること

- Luaでゲームを作成・実行し、MCP経由でClaude Code、Codex、CursorなどのコーディングAIを接続できます。アプリで開いたゲームにローカル接続し、AIと制作者が実行画面を確認できます。Linux、Windows、ウェブ向けにゲームをパッケージ化できます。

## 目的・背景

- READMEは本プロジェクトを、コーディングAIがLuaでゲームを作り、エンジンが実行画面を表示して配布用にまとめるための環境と説明しています。組み込みモデルはありません。

## 依存関係

- ビルドにはRust stable（依存関係が1.95以上を要求）、Lua用Cコンパイラが必要です。LinuxではALSA開発ヘッダーとpkg-configも必要です。

## 実行条件

- README記載のビルド対象はLinux x86_64・ARM64、Windows x86_64です。macOS用スクリプトはあるものの、Mac上では未実行です。デスクトップアプリはアカウント不要。オンラインエディタは無料アカウントで利用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをチェックアウトし、必要なRust・Cコンパイラ等を用意して `cargo run --release -p pxs-editor` を実行します。アプリでゲームを開いて「Connect your AI」を選びます。Claude CodeやCodexでは表示された設定行をコピーし、その他のMCPクライアントはエンジンを `--mcp` 付きでローカルサーバーとして起動できます。

## 変更履歴

- 2026-12-27: 初回登録
