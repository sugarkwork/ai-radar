---
name: "OpenGame Game UI Database"
genre: "coding-agent"
url: "https://github.com/opengamehq/game-ui-database"
repo: "opengamehq/game-ui-database"
license: "unknown"
stars: 66
language: "unknown"
created: "2026-12-15"
updated: "2026-12-20"
forks: 4
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 944
archived: false
flags: ["unverified"]
risk_notes: "ライセンス識別子は取得済み情報で確認できません。READMEは利用可能な用途と再配布制限を説明していますが、詳細な条件はLICENSE.mdの確認が必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2135223243271467414"]
fetched_at: "2026-12-22T09:35:20.973264+00:00"
---

# OpenGame Game UI Database

## 出来ること

- READMEによると、ゲームに着想を得たUI画面を、ゲーム名・画面種別・描画スタイルなどで検索できます。画面の検索・詳細取得、セット内の全画面取得、セットに付属するゲームプレイ動画の取得をMCPサーバーから利用できます。CLIと読み取り専用HTTP APIも案内されています。README記載の収録数は15,112画面、1,574セットです。これらの機能・収録数はREADMEの説明であり、独立した実測ではありません。

## 目的・背景

- ゲーム全体のUI構成や画面デザインを参照するためのデータベースとして紹介されています。READMEは各セットを一つのゲームのUI一式として説明し、画面画像と、そのセットの画面を動かした6秒のゲームプレイクリップを含むとしています。

## 依存関係

- READMEのMCP接続例はリモートHTTPサーバー `https://gui.opengame.io/mcp` を指定し、APIキー不要としています。CLIの例は `npx @opengamehq/cli` を使用します。実行環境のバージョンや追加依存関係はREADME本文では確認できません。

## 実行条件

- README記載のMCP手順では、利用中のエージェントのMCP設定にサーバー名 `opengame-gui` とURL `https://gui.opengame.io/mcp` を追加します。Claude Code、Gemini CLI、Cursor、Codex、VS Code向けの設定例があります。READMEはアカウントとAPIキーが不要と説明しています。保存済みライブラリを取得するAPIはOpenGameのreadスコープ付きトークンを必要とする、とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPを使う場合は、利用するエージェントのMCP設定に `opengame-gui` を追加し、URLを `https://gui.opengame.io/mcp` に設定します。Claude CodeのREADME例は `claude mcp add --transport http opengame-gui https://gui.opengame.io/mcp` です。CLIを使う例は `npx @opengamehq/cli gui search inventory --style pixel-art`。HTTP APIでは `GET https://gui.opengame.io/v1/search?q=zelda&type=inventory` のように検索できます。手順と利用条件はいずれもREADME記載で、実用性や再現性は独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
