---
name: "muse-bot"
genre: "coding-agent"
url: "https://github.com/OpenSWE/muse-bot"
repo: "OpenSWE/muse-bot"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-10-25"
updated: "2026-10-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 93
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はMuse Code向けに記憶・サンドボックス・マルチエージェント機能を追加するプラグイン群として紹介するが、READMEはmuse.aiエージェント用CLIと説明しており、挙げられたプラグイン機能を記載していない。両者の関係は不明。 元投稿は、Muse Codeに記憶・サンドボックス・マルチエージェント機能を加えるプラグインとして紹介しているが、添付READMEの対象はmuse.aiエージェント用CLIで、記載された機能も異なる。投稿の説明と本リポジトリの関係は確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:47:44.917770+00:00"
---

# muse-bot

## 出来ること

- muse.aiのエージェントをターミナルから操作するCLI。チャット、サイドチャット、フィード、目標、アイデア、セッションの閲覧・管理、ゲートウェイの258メソッド呼び出しに対応するとREADMEにある。各コマンドは標準出力にJSONを出力する。

## 目的・背景

- muse.aiにはmacOSアプリとWebアプリがあるとして、スクリプトやターミナルから操作する手段を提供する。コーディングエージェント向けの操作スキルも同梱される。

## 依存関係

- npmで導入する場合はNode.js 24以降。PyPIのスタンドアロンバイナリはNode.js不要とREADMEに記載。Chrome経由の認証情報取得にはagent-browserを使用し、必要時にnpmでインストールする。ego lite経由ではego-browser CLIを使う。

## 実行条件

- muse.aiにログイン済みのGoogle Chromeまたはego liteが必要。Chromeを使う場合はmuse.aiのタブを開き、リモートデバッグ接続またはChromeのリモートデバッグ設定を利用する。ログインCookieをDevToolsからインポートする方法も記載されている。PyPIホイールの対応環境はmacOS 13以降（arm64、x64）とglibc 2.17以降のLinux（x64、arm64）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：`npm i -g muse-bot`で導入し、Chromeまたはego liteでmuse.aiにログインしてから`muse-bot status`などのコマンドを実行する。明示的にCookieを取得する場合は`muse-bot auth export`。対話利用は`muse-bot`、メッセージ送信は`muse-bot send "summarize my unread" --wait 120`。

## 変更履歴

- 2027-01-01: 初回登録
