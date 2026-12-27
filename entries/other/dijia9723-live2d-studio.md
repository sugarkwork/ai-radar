---
name: "Live2D Studio"
genre: "other"
url: "https://github.com/dijia9723/live2d-studio"
repo: "dijia9723/live2d-studio"
license: "unknown"
stars: 332
language: "Go"
created: "2026-11-17"
updated: "2026-12-17"
forks: 70
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 40
size_kb: 133420
archived: false
flags: ["unverified"]
risk_notes: "READMEの提示内容が途中で切れているため、見えていない箇所の依存関係や実行条件、ライセンス条件は確認できない。機能説明はREADME記載に基づき、独立した動作確認ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131237541223297312"]
fetched_at: "2026-12-27T20:49:04.755602+00:00"
---

# Live2D Studio

## 出来ること

- Live2Dモデルの表示、マウストラッキング、カメラ動作トラッキング、表情・モーション、背景切り替えに対応。キャラクター設定や記憶、チャット、履歴、カメラ、ライブモードをまとめたワークベンチを備える。テキストチャットはOpenAI Chat Completions互換APIとストリーミングに対応し、ローカルOllamaモデルの検出・選択も案内されている。画像入力、音声入力、音声出力、セッション保存、透明なデスクトップペットウィンドウもREADMEに記載。画像入力はvision対応モデルが必要。口のアニメーションは再生状態に基づき、音素や音声エネルギーに基づく精密なリップシンクではないと説明されている。

## 目的・背景

- READMEでは、Wails 3 + Go / Gin + Eino + React / TypeScriptで作られ、Open-LLM-VTuberを参考に書き直したデスクトップAIコンパニオンスタジオと説明。ローカルでLive2Dモデルを表示・設定し、キャラクターとのチャットやデスクトップペット表示を行う用途。

## 依存関係

- README冒頭にはWails 3、Go、Gin、Eino、React、TypeScriptの記載がある。コーディングモードのPiランタイムにはNode.js 22.19以降が必要と記載されている。提示されたREADMEが途中で切れているため、全機能の依存関係は確認できない。

## 実行条件

- READMEはリリース版のダウンロードとソースからのビルドを案内している。コーディングモードのPiランタイムにはNode.js 22.19以降が必要。画像入力にはvision対応モデルが必要で、ブラウザー音声機能の利用可否はブラウザー、WebView、システムに依存すると記載。提示部分だけでは全OSの対応状況や全機能の条件は確認できない。

対応言語: READMEに英語・簡体字中国語・日本語の版リンクがある。機能が受け付ける自然言語の範囲は提示範囲では不明。（出典: https://github.com/dijia9723/live2d-studio）
日本語対応: README自体には日本語版へのリンクがあるが、チャット等の機能における日本語対応は提示された資料から確認できない。（出典: https://github.com/dijia9723/live2d-studio）

## 最短手順

- READMEのQuick startにリリース版のダウンロードとソースからのビルドが案内されている。提示されたREADMEはコマンド例の途中で終わっているため、再現可能な具体的な起動手順は確認できない。

## 変更履歴

- 2026-12-27: 初回登録
