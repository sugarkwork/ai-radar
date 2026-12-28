---
name: "Hermes Live Voice"
genre: "agent-framework"
url: "https://github.com/bielcarpi/hermes-live-voice"
repo: "bielcarpi/hermes-live-voice"
license: "MIT"
stars: 105
language: "TypeScript"
created: "2026-06-23"
updated: "2026-12-24"
forks: 18
open_issues: 4
commits_30d: 54
commit_cadence: "daily"
commits_90d: 96
size_kb: 2858
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2137398217482306000"]
fetched_at: "2026-12-28T05:52:26.763010+00:00"
---

# Hermes Live Voice

## 出来ること

- Hermes Agentが作業している間も音声で話しかけられ、依頼後に別の会話を続けられます。READMEによると、返答への割り込み、実行中タスク・結果の表示、タスクの停止に対応します。音声プロバイダーはMac上のローカル実行、OpenAI Realtime、Gemini Liveから選択できます。

## 目的・背景

- Hermesのホスト型ライブ音声とは別に、Mac上で音声を処理する選択肢や、複数タスクの進行状況を確認できる画面、独自アプリ向けブラウザクライアントを提供するプロジェクトです。

## 依存関係

- Hermes Agent 1.1.0以降（DesktopまたはWebapp）とNode.js 20.3以降が必要です。Mac上のローカル音声を使う場合はApple Silicon、メモリ12 GB、uvが必要とREADMEにあります。OpenAIまたはGeminiを使う場合は、それぞれのAPIキーが必要です。

## 実行条件

- READMEのQuick startでは、`npm install --global hermes-live-voice`、続けて`hermes-live setup`を実行します。セットアップ後、Hermes Market → PluginsでLive Voiceを有効にし、チャットの入力欄横にある⚡ボタンから利用します。ローカル音声はMac向けとして説明され、Linux・Windowsでは音声サーバーを別途実行する案内があります。

対応言語: Macローカル音声では、音声認識は25の欧州言語に対応し、音声出力は英語、スペイン語、フランス語、イタリア語、ポルトガル語、ヒンディー語とREADMEに記載されています。OpenAI・Gemini利用時の言語対応範囲はREADMEに記載がありません。（出典: https://github.com/bielcarpi/hermes-live-voice）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes Agent 1.1.0以降とNode.js 20.3以降を用意します。
2. `npm install --global hermes-live-voice`を実行します。
3. `hermes-live setup`を実行し、音声プロバイダーを選びます。
4. Hermes Market → PluginsでLive Voiceを有効にします。
5. チャットを開き、入力欄横の⚡ボタンから話します。

## 変更履歴

- 2026-12-28: 初回登録
