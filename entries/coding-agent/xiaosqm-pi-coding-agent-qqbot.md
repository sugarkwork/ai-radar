---
name: "Pi Coding Agent QQBot"
genre: "coding-agent"
url: "https://github.com/XiaoSQM/pi-coding-agent-qqbot"
repo: "XiaoSQM/pi-coding-agent-qqbot"
license: "Apache-2.0"
stars: 3
language: "TypeScript"
created: "2026-07-08"
updated: "2026-07-23"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 412
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能や安全対策は作者の説明に基づく。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136718747243078143"]
fetched_at: "2026-12-26T21:48:45.382567+00:00"
---

# Pi Coding Agent QQBot

## 出来ること

- QQのテキスト、画像、音声、対応ファイルをPi Coding Agentの独立したQQセッションへ送り、Piの最終応答をQQへ返す拡張。READMEでは、許可リスト、QQ側のセッション管理コマンド、実行中の同一会話への追加指示、管理者によるローカルファイル送信なども説明されている。

## 目的・背景

- QQの会話からローカルのPi Coding Agentを利用するための拡張。READMEは、QQがローカルエージェントの遠隔操作面になるため、信頼できるQQ openidやグループだけを許可するよう注意している。

## 依存関係

- Pi Coding Agentの拡張として動作し、QQ公式Bot APIのWebSocketゲートウェイと受動返信APIを利用する。任意でOpenAI互換STTを設定できる。READMEには実行時の依存パッケージ一覧の記載はない。

## 実行条件

- Piの拡張ディレクトリへ導入し、Piのグローバル拡張設定で有効化する。QQ BotのappIdとclientSecretを設定する。allowUsersとallowGroupsが両方空の場合、実際のQQ受信メッセージや添付ファイルを処理・ダウンロードしない。出力ファイル送信は既定で無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `mkdir -p ~/.pi/agent/extensions && cd ~/.pi/agent/extensions && pi install npm:@xsqm/pi-qqbot`。設定例を`~/.pi/agent/pi-qqbot.json`へ置き、QQ Botの認証情報と許可するユーザーまたはグループを設定してから、Piで拡張を有効化する。

## 変更履歴

- 2026-12-26: 初回登録
