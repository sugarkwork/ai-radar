---
name: "grokbot-bridge"
genre: "mcp-server"
url: "https://github.com/hetaoBackend/grokbot-bridge"
repo: "hetaoBackend/grokbot-bridge"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-11-21"
updated: "2026-11-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 510
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された動作・制約は作者による説明で、独立した実機検証は未実施。ローカルキャッシュ形式は非公開で、Grok Botの更新により変わる可能性がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125152674861498873"]
fetched_at: "2026-12-28T01:17:26.909553+00:00"
---

# grokbot-bridge

## 出来ること

- READMEによると、MCPサーバーが4つのツール（Bot一覧、キャッシュ済みメッセージの読み取り、Routine webhook経由のタスク送信と返信待機、既存リクエストの返信待機）を提供する。タスク送信後は、Botの返信に付けたrequest_idタグをローカルキャッシュから探して応答を返す。

## 目的・背景

- READMEは、公開Grok BotチャットAPIがなく、UI自動化ではフォーカスを奪う問題に対し、Routine webhookとデスクトップアプリのローカルキャッシュ同期を組み合わせる目的を説明している。非公式ソフトウェアであり、xAI等とは提携していない。

## 依存関係

- README記載の要件はmacOS、Node.js 20以降、ログイン済みで起動中のGrok Botデスクトップアプリ。askを使う場合はRoutine対応プランとBotごとのwebhook Routineが必要。Claude Code、Codex、MiniMax Code、CursorなどMCPクライアントから利用する手順が記載されている。

## 実行条件

- READMEではWindowsとLinuxは非対応。ローカルキャッシュの読み取りにはRoutine不要だが、askによる送信にはRoutine設定が必要。アプリが起動・同期中であることが必要で、キャッシュポーリングはリアルタイムイベント配信ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のClaude CodeまたはCodex用コマンドでプラグインを追加するか、別のMCPクライアントにREADMEのmcpServers設定を追加する。2. Grok Bot上で`npx -y github:hetaoBackend/grokbot-bridge routine-prompt`の出力を対象Botに送り、webhook-onlyのRoutineを作成する。3. `npx -y github:hetaoBackend/grokbot-bridge setup "Bot名"`でwebhook URLとキーを保存する。4. `doctor`でキャッシュとwebhookを確認し、MCPクライアントからaskを使う。返信待ちが`pending`なら、同じタスクを再送せず`wait_reply`を使う。これらはREADMEに記載された手順で、実機での再現確認は行っていない。

## 変更履歴

- 2026-12-28: 初回登録
