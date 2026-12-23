---
name: "Voice Unleashed"
genre: "tts-audio"
url: "https://github.com/TacoTakumi/hermes-voice-unleashed"
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者によるもの。日本語の音声認識・音声合成への対応は添付READMEでは不明。"
repo: "TacoTakumi/hermes-voice-unleashed"
stars: 24
forks: 1
open_issues: 0
size_kb: 1884
language: "Python"
created: "2026-11-07"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122902662765060205"]
fetched_at: "2026-12-23T13:12:30.839253+00:00"
---

# Voice Unleashed

## 出来ること

- 作者の説明では、ブラウザーから Hermes と双方向に音声会話でき、読み上げ中の割り込み、承認への音声回答、ツール実行の表示、既存セッションの再開に対応する。

## 目的・背景

- 端末や画面から離れても Hermes を音声で操作し、会話や実行状況を確認するためのプラグイン。

## 依存関係

- Hermes Agent 0.22.7 以降と、Hermes ゲートウェイから接続可能な VoiceManager 0.7.0 以降が必要。作者は 0.9.1 以降を推奨している。

## 実行条件

- ブラウザーのマイクとスピーカーを使用する。別端末では HTTPS またはブラウザーの安全なオリジン設定が必要。HTTP では音声とトークンが暗号化されずに通信される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hermes plugins install TacoTakumi/hermes-voice-unleashed` を実行する。
2. VoiceManager ホストで `voicemanager user token add you hermes-voice-unleashed` を実行する。
3. Hermes プロファイルの `.env` に `VOICE_UNLEASHED_TOKEN`（長いランダム文字列）、`VOICE_UNLEASHED_VOICEMANAGER_URL`、`VOICE_UNLEASHED_ALLOWED_USERS=owner` を設定する。必要なら `VOICE_UNLEASHED_VOICEMANAGER_TOKEN` に発行されたトークンを設定する。
4. ゲートウェイを再起動し、ログの `voice_unleashed connected` を確認する。
5. HTTPS のページをトークン付きで開き、セッションを選んでマイクを許可する。

## 変更履歴

- 2026-12-23: 初回登録
