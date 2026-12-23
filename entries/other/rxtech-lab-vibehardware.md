---
name: "VibeHardware"
genre: "other"
url: "https://github.com/rxtech-lab/VibeHardware"
repo: "rxtech-lab/VibeHardware"
stars: 3
forks: 0
open_issues: 1
size_kb: 187344
language: "Swift"
created: "2026-12-17"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2133988931427336693"]
fetched_at: "2026-12-23T09:19:21.279575+00:00"
---

# VibeHardware

## 出来ること

- チャットでハードウェアの案を説明し、配線とファームウェアを調整できる。READMEでは3Dモデル上のボタンでLEDを操作する例を紹介している。iPhoneまたはApple Vision Proとのペアリングにも対応すると説明されている。

## 目的・背景

- 実物を作る前にMac上で設計を調整し、3Dで試すためのツール。

## 依存関係

- XcodeとVibeHardware.xcodeprojを使用する。追加の依存関係はREADMEに記載なし。

## 実行条件

- Apple silicon搭載Mac、macOS 26以降。iPhoneまたはApple Vision Proはペアリングして試す場合に使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. XcodeでVibeHardware.xcodeprojを開き、VibeHardwareスキームを実行する。
2. 新規ドキュメントでPreview Starterを選ぶ。
3. 3Dモデルのボタンを押し続け、LEDの点灯を確認する。
4. Accept Designをクリックし、View → Editorを開く。
5. Examples → Press to toggleを選び、Applyをクリックする。READMEによれば、以後は押すたびにLEDの点灯状態が切り替わる。

## 変更履歴

- 2026-12-23: 初回登録
