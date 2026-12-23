---
name: "AnyDive"
genre: "agent-framework"
url: "https://github.com/jd-opensource/AnyDive"
flags: ["unverified"]
risk_notes: "macOS版は未公証の開発ビルド、Windows版は未署名プレビュー。外部モデル利用時は画面情報等の送信に注意。対応する自然言語の範囲は取得済みREADMEでは不明。"
repo: "jd-opensource/AnyDive"
stars: 752
forks: 66
open_issues: 5
size_kb: 4097
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 88
commits_90d: 88
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Ryrenz/status/2133995730683519242"]
fetched_at: "2026-12-23T09:01:56.298632+00:00"
---

# AnyDive

## 出来ること

- READMEによると、音声・テキストでコンピューター操作やロボット操作のタスクを指示し、途中で一時停止・修正・再開できる。Android操作やロボットシミュレーションの手順も掲載されている。

## 目的・背景

- Computer-Use Agents（CUA）とRobot-Use Agents（RUA）を統合し、実行中の操作を対話的に制御するためのフレームワーク。

## 依存関係

- デスクトップ操作には画像入力とツール呼び出しに対応する視覚モデルが必要。音声入力は任意で、MacではApple SpeechまたはRealtimeプロバイダーを選択できる。

## 実行条件

- デスクトップはApple silicon MacまたはWindows 11 x64。Android 13以上の端末操作にはMacと同一の信頼できるLANが必要。ロボット操作デモにはLinuxシミュレーションホストまたはNVIDIA GPUサーバーとブラウザーを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mac版の対応DMGとSHA-256ファイルを取得し、検証後にApplicationsへ配置する。Settings → Connectionで視覚モデルのAPI接続先・キー・モデルIDを設定して保存する。画面収録とアクセシビリティを許可し、Recheckを押す。Visionを有効にしてPreviewで計画を確認し、Controlで実行する。READMEの例は電卓で37×16を計算する操作。

## 変更履歴

- 2026-12-23: 初回登録
