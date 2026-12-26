---
name: "StreamCore"
genre: "tts-audio"
url: "https://github.com/streamcoreai/streamcore-server"
repo: "streamcoreai/streamcore-server"
stars: 269
forks: 42
open_issues: 23
size_kb: 25951
language: "Go"
created: "2026-03-28"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 37
commits_90d: 55
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2136825612337811790"]
fetched_at: "2026-12-26T15:24:20.800974+00:00"
---

# StreamCore

## 出来ること

- READMEでは、WebRTC音声をWHIP（RFC 9725）で扱い、Pion STUN/TURN、適応型VAD、発話の割り込み処理、STT→LLM→TTSのストリーミングを提供すると説明している。ブラウザー、モバイル、バックエンド、CLI、SIP電話、ESP32向けの接続先も挙げている。

## 目的・背景

- AI音声アプリのリアルタイムなメディア経路を担い、エージェントのプロンプト、ツール、モデル、業務ロジックは利用者側に残す設計。READMEの性能表では、同一マシン・同一プロバイダー構成で20並列時の発話終了から初音までのP50/P90を、変更前2,598/3,138 ms、現在1,417/1,570 msと報告している。README記載の作者側測定であり、独立した再測定ではない。プロバイダー遅延が各ターンの大部分を占め、実際の数値は変動するとREADMEも注記している。

## 依存関係

- クイックスタートではGo 1.25以上またはDockerを案内し、通常構成ではSTT・LLM・TTSプロバイダーのAPIキーが必要としている。APIキーなしのローカル実行方法としてOllama + VibeVoiceを案内。

## 実行条件

- READMEの最短例はconfig.toml.exampleをconfig.tomlへコピーしてプロバイダー認証情報を設定し、go run . を実行する手順。サーバーは:8080で待ち受ける。READMEにはTURNポートと本番向けの案内先も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Go 1.25以上またはDockerを用意する。2. config.toml.exampleをconfig.tomlへコピーし、STT・LLM・TTSの認証情報を設定する。3. go run . を実行する。APIキーを使わない場合はREADMEのOllama + VibeVoiceによるローカル構成を参照する。

## 変更履歴

- 2026-12-26: 初回登録
