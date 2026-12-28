---
name: "dji-vibe-mic"
genre: "other"
url: "https://github.com/Misakago/dji-vibe-mic"
repo: "Misakago/dji-vibe-mic"
license: "MIT"
stars: 1
language: "Swift"
created: "2026-12-28"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 7905
archived: false
flags: ["unverified"]
risk_notes: "READMEでは初代送信機とUSBレシーバーの動作確認が未完了とされ、三回押しの誤認識について追加の実機テストが必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137559208438735244"]
fetched_at: "2026-12-28T15:37:52.879482+00:00"
---

# dji-vibe-mic

## 出来ること

- 初代DJI Mic Mini送信機のペアリングボタンを、macOSの仮想入力デバイスとショートカットに接続するメニューバーアプリ。既定の割り当ては、1回押しでディクテーション開始・停止、2回押しでReturn、3回押しでCommand+Z。Returnの動作はアプリにより送信・改行・確定などに変わる。READMEによると、音声認識は利用者が選んだディクテーションクライアントが行う。

## 目的・背景

- マイク送信機のボタンから、短い音声入力、編集の取り消し、送信操作を行うための独立したオープンソースプロジェクト。READMEはDJI、OpenAI、Appleとの提携・推奨関係がないと説明している。

## 依存関係

- Homebrew経由の導入には標準位置のHomebrew、Apple silicon Mac、macOS 26以降、Swift 6.2以降とmacOS 26 SDK以降を備えたXcodeまたはCommand Line Toolsが必要。初回設定ではBluetoothとアクセシビリティの許可が必要で、USB接続時のボタンイベントにはInput Monitoring、USB音声転送にはアプリのマイク許可が必要とREADMEに記載。

## 実行条件

- Apple silicon搭載Mac、macOS 26以降。Homebrewで導入するビルドはad hoc署名で、Appleによる公証は受けていない。READMEは初代送信機とUSBレシーバーのハードウェアテストが未完了とし、三回押しが二回押しとして扱われる可能性を説明している。

対応言語: アプリのインターフェース言語は英語、簡体字中国語、日本語、韓国語。これはアプリUIの言語情報であり、ディクテーションクライアントの音声認識言語を示すものではない。（出典: https://github.com/Misakago/dji-vibe-mic）
日本語対応: アプリのUIは日本語対応。音声認識の日本語対応はREADMEのこの記述からは確認できず、選択するディクテーションクライアントに依存する。（出典: https://github.com/Misakago/dji-vibe-mic）

## 最短手順

- README記載の手順: 1) `brew install --cask misakago/tap/dji-vibe-mic` で導入。2) DeviceからStart Listeningを選び、送信機をmacOS Bluetooth設定で接続してBluetooth許可を与える。3) Practiceでボタン間隔を試す。4) ディクテーションクライアントの入力に「听写麦克风」を選び、グローバル開始・停止ショートカットを⌃⌥Dに設定する。5) アクセシビリティ許可後、空の文書でキー操作を確かめてから利用する。

## 変更履歴

- 2026-12-28: 初回登録
