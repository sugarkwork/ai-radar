---
name: "Go Anything"
genre: "coding-agent"
url: "https://github.com/boracomet/go-anything"
repo: "boracomet/go-anything"
license: "MIT"
stars: 570
language: "Go"
created: "2026-12-02"
updated: "2026-12-22"
forks: 46
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17007
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発中と明記し、利用可能なコマンドはdocs/STATUS.mdを参照するよう案内していますが、その内容は今回の添付資料に含まれていません。記載された全機能の現行利用可否は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131350926535348542"]
fetched_at: "2026-12-27T18:16:04.130662+00:00"
---

# Go Anything

## 出来ること

- アプリの処理を記録し、Go移植版と元アプリの結果を照合するツールです。READMEでは、単体処理のrecord/diff/gateに加えて、CLIやHTTPサーバーの記録、段階的な移行、差分検出などを説明しています。

## 目的・背景

- 元アプリの振る舞いを保ちながらGoへ移行することを目的としています。READMEによると、応答だけでなく、CLIの終了コード・標準出力・標準エラー・書き込みファイルや、設定した場合の外部通信・メール・データベース状態も記録して照合します。

## 依存関係

- READMEのソースインストール手順ではGo 1.25以上とCコンパイラが必要です。agent連携ではClaude Code、Codex、Cursor、Gemini CLI、OpenCode、VS Code with GitHub Copilotをsetupの対象として列挙し、その他のMCPクライアントはgo-anything mcpを案内しています。

## 実行条件

- READMEにはGo install、Homebrew、Scoop、GitHub Releasesからの導入方法が記載されています。録画処理は元アプリのコードを実行するため、READMEはコピー上で作業しテスト用データベースを使うよう注意しています。sandbox利用時のOS別条件や各コマンドの現行対応状況は、添付READMEだけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、coding agentに「go install github.com/boracomet/go-anything/cmd/go-anything@latest」で導入し、「go-anything setup」を実行した後、「go-anything go -- <slow command of this app>」で移行を進め、「go-anything gate」が通るまで作業するよう指示します。手順の記載は確認できますが、今回、実機での実行はしていません。

## 変更履歴

- 2026-12-27: 初回登録
