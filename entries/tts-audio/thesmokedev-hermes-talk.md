---
name: "Hermes Talk"
genre: "tts-audio"
url: "https://github.com/TheSmokeDev/hermes-talk"
repo: "TheSmokeDev/hermes-talk"
license: "MIT"
stars: 223
language: "Python"
created: "2026-08-02"
updated: "2026-12-14"
forks: 41
open_issues: 15
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 12982
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131600013708980392"]
fetched_at: "2026-12-27T14:20:12.174453+00:00"
---

# Hermes Talk

## 出来ること

- Hermes Agentに双方向の音声対話を追加するプラグイン。ターミナル、Discord音声チャンネル、Hermes dashboardのTalkタブ、Hermes Desktopで利用でき、話している途中で応答を遮って発話できるとREADMEに記載されています。Hermes Agentのツールを使い、長い作業をバックグラウンドエージェントに渡す機能も説明されています。

## 目的・背景

- 既存のHermes Agent環境に、話しかけて音声で応答を受けるリアルタイム音声機能を追加するプラグインです。単体アシスタントではなく、Hermesの通常のターン式音声モードを置き換えるものでもないとREADMEに記載されています。

## 依存関係

- Python 3.11以上とHermes host v0.23.0以上が必要です。Pythonでマイク・スピーカーを使う場合は `pip install "hermes-talk[audio]==0.25.0"` を実行します。GPT-Live、共有タスク添付、Codex workersには追加のhost機能が必要とREADMEにあります。

## 実行条件

- README記載の導入手順に従ってプラグインをインストールし、gateway、dashboard、Desktopを再起動します。DesktopではCapabilities → PluginsでHermes TalkのDesktop側機能を有効にする必要がある場合があります。音声プロバイダーごとに認証条件が異なり、READMEにはOpenAI Realtime、Grok Voice、Gemini Live、local laneなどが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ターミナルでは `hermes talk` を実行して発話します。Discordでは先に `/voice join` で音声チャンネルへ接続し、続けて `/talk join` を実行します。Dashboardでは `hermes dashboard` を起動してTalkタブを開き、音声ボタンを押してマイクを許可します。

## 変更履歴

- 2026-12-27: 初回登録
