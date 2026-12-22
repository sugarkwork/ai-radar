---
name: "Ui_Nexus_Agent"
genre: "mcp-server"
url: "https://github.com/khangvicky/Ui_Nexus_Agent"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は実行中でも直ちに割り込み配信すると述べるが、READMEではClaude Codeの実行中の配信はターン終了時とされている。"
repo: "khangvicky/Ui_Nexus_Agent"
stars: 92
forks: 12
open_issues: 0
size_kb: 146928
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134843370866684301"]
fetched_at: "2026-12-21T07:25:30.046550+00:00"
---

# Ui_Nexus_Agent

## 出来ること

- Claude Code、Codex、Antigravityなどのチャットをタイトルで指定してメッセージを送れる。nexus_send、nexus_reply、nexus_inbox、nexus_find、nexus_historyの5ツールを提供する。配信方式はクライアントごとに異なる。Claude Codeの実行中のターンへの配信はターン終了時になるとREADMEは説明している。

## 目的・背景

- 同一PC上のAIチャット間で手動のコピー操作を減らすための仕組み。各アプリの会話ストアからタイトルを読み取り、メッセージをローカルファイルに原子的に書き込む。Codexではキューとフック、Antigravityではサイドカーを利用する。

## 依存関係

- Windows、Node.js 24以上、接続先のデスクトップアプリが必要。READMEでは外部依存なしと説明されている。配信は各アプリのフックやCLI機能に依存する。

## 実行条件

- 各アプリを一度起動してから導入する。インストーラーは設定変更前にバックアップを作成する。CodexではSettings > Hooksから4つのフックをTrust allで信頼する必要がある。未設定の場合、実行中のチャットへのメッセージはターン終了まで待機する。アプリ更新後は--checkで確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/khangvicky/Ui_Nexus_Agent.git
2. cd Ui_Nexus_Agent
3. node scripts/install.mjs
4. アプリを再起動し、Claudeでは新しいチャットを開く。Codexのフックを信頼する。
5. node scripts/install.mjs --check を実行し、全項目が✓か確認する。
6. チャットで送信先のタイトルを指定する。削除時は node scripts/install.mjs --uninstall を使用する。

## 変更履歴

- 2026-12-22: 初回登録
