---
name: "Dictator for Windows"
genre: "agent-framework"
url: "https://github.com/sarvarbekabdupattoyev/dictator-win"
repo: "sarvarbekabdupattoyev/dictator-win"
license: "Apache-2.0"
language: "Python"
created: "2026-12-03"
updated: "2026-12-17"
forks: 77
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5927
archived: false
stars: 1293
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2131927247414251726"]
fetched_at: "2026-12-27T06:23:03.922663+00:00"
---

# Dictator for Windows

## 出来ること

- Windows上でデスクトップアプリやファイルを操作し、Chromeでウェブ検索できます。Telegramチャットの検索・要約・返信や、スマートフォンから個人用ボット経由でタスクを送る機能、タイマー・定期タスク、MCPツールの追加にも対応するとREADMEに記載されています。Hermes AgentはWindows上またはDocker環境で実行できます。

## 目的・背景

- TelegramのmacOS版Dictatorを基にした、独立したWindows移植プロジェクトです。READMEによると、macOS版にあるTelegram画面を変更するウィジェットやアドオンはWindows版にはなく、Windows版ではPowerShell/COMとUI Automationを使います。

## 依存関係

- インストーラーはPython 3.12.15、uv 0.13.5、Pythonライブラリ、Hermes Agentなどを取得するとREADMEに記載されています。選択した場合はDocker Desktop、Ollama、Whisper、HindsightとPostgreSQL等も導入されます。

## 実行条件

- README記載の対象OSは64-bit Windows 10 version 1809以降またはWindows 11です。インストーラーを実行すると必要コンポーネントをダウンロードします。ネイティブモードではWindowsユーザー権限で動き、Dockerモードではエージェントをコンテナ内で実行できます。

対応言語: READMEはアプリがウズベク語、英語、ロシア語に対応すると記載。Whisperによる音声入力の対応言語範囲はこの記載からは確定できない。（出典: https://github.com/sarvarbekabdupattoyev/dictator-win）
日本語対応: READMEに挙げられたアプリの言語はウズベク語、英語、ロシア語で、日本語対応は明記されていないため不明。（出典: https://github.com/sarvarbekabdupattoyev/dictator-win）

## 最短手順

- GitHub Releasesから `Dictator-Setup-<version>.exe` を取得して実行し、セットアップで実行モードとモデルプロバイダーを選びます。初回起動後、Modelページでプロバイダーを設定し、HomeでStartを選ぶとChatページから利用できます。Telegram連携はTelegramページでアカウント情報を設定します。

## 変更履歴

- 2026-12-27: 初回登録
