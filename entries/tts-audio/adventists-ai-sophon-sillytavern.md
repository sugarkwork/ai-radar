---
name: "Sophon Voice Call for SillyTavern"
genre: "tts-audio"
url: "https://github.com/adventists-ai/sophon-sillytavern"
repo: "adventists-ai/sophon-sillytavern"
license: "Apache-2.0"
stars: 12
language: "JavaScript"
created: "2026-11-19"
updated: "2026-12-15"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 8389
archived: false
flags: ["unverified"]
risk_notes: "日本語を含む対応言語の範囲はREADMEから確認できない。APIの無料利用は新規アカウント向け3時間と記載されているが、提供期間やアカウント作成時のカード要否は不明。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/BKJinAI/status/2123275865257807933"]
fetched_at: "2026-12-24T17:15:24.910967+00:00"
---

# Sophon Voice Call for SillyTavern

## 出来ること

- SillyTavernのキャラクターとリアルタイムの全二重音声通話を行う拡張。通話中に割り込むとキャラクターが応答を止め、キャラクターカードや直近のチャットを通話に引き継ぐ。内蔵音声またはクローン音声を使え、キャラクターの発話をチャットへ書き戻す設定もある。

## 目的・背景

- テキストチャット中のキャラクターと音声で会話し、発話や割り込みをチャット履歴と連携させることを目的とする。READMEは全二重通話、キャラクター設定の引き継ぎ、音声選択を機能として説明している。

## 依存関係

- SillyTavern拡張として利用する。自前運用ではSophon-Realtimeサーバーが必要。README記載のGPU構成はモデルとビルドにより異なり、4B Tag W4／4B Flashは24 GB GPU 1基、32B Tag／Flash／E2Eは80 GB GPU 1基など。API利用ではAdventists APIのアカウントとAPIキーが必要と記載されている。

## 実行条件

- ブラウザーのマイク利用にはSillyTavernをlocalhostまたはHTTPSで開く必要がある。READMEはヘッドホンの使用を推奨し、グループチャットは未対応としている。GPU要件はモデル別にREADME記載の値を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SillyTavernのExtensions → Install extensionで https://github.com/adventists-ai/sophon-sillytavern を指定して導入する。自前GPUの場合はSophon-Realtimeサーバーを起動し、拡張設定でMy own serverを選びサーバーアドレスとv1/v2を指定して接続テストを行う。APIの場合はAdventists APIでキーを作成し、拡張設定でAdventists API、接続先、キー、モデルを設定して接続テストを行う。1対1チャットで電話ボタンまたは /sophon-call を使って通話を開始する。

## 変更履歴

- 2026-12-24: 初回登録
