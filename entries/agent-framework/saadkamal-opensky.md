---
name: "Opensky"
genre: "agent-framework"
url: "https://github.com/saadkamal/opensky"
repo: "saadkamal/opensky"
license: "MIT"
stars: 1244
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-16"
forks: 227
open_issues: 33
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 78482
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応OS・手順は配布者の説明に基づき、この審査では実機での動作を独立検証していない。Windowsでは昇格したウィンドウを操作できないとREADMEに記載。Linuxではデスクトップ環境ごとに必要なツールや制限が異なる。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AgentSparko/status/2132814418312380491"]
fetched_at: "2026-12-16T06:41:57.008404+00:00"
---

# Opensky

## 出来ること

- 公式READMEは、音声またはテキストでデスクトップを操作し、アプリを開く、ボタンを指す、クリックする、スクロールする、入力する機能を説明している。ChatGPTをCodex経由で使う、Gemini Liveで画面を共有する、OllamaとWhisperでオフライン利用する接続方法も案内されている。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEはOpenskyをOpenAI Skydiveのオープンソース代替として紹介している。

## 依存関係

- 接続方式によって異なる。READMEでは、音声・画面についてモデルや接続先に応じた設定を案内しており、Linuxではデスクトップツールが必要とされる。具体的な依存関係は利用する接続方式とOSのガイドを参照。

## 実行条件

- README記載の対象はmacOS、Windows、Linux。配布物はmacOS Apple Silicon、Windows x64、Linux x64向け。初回起動時にモデル接続の選択とOS権限の確認があり、画面操作や音声利用には設定に応じた許可が必要。Windowsでは昇格したウィンドウを操作できない。Linuxはデスクトップ環境ごとに条件が異なり、niri/Swayの実験モードでは単一ディスプレイ上のscroll、screenshot、open、labelのみ利用可能で、キーボードコマンド、音声、モデル要求は無効と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、配布物を起動し、接続するモデルを選ぶ。Continue → Check all permissionsを選び、OSに応じて必要なアクセシビリティ、画面収録、マイク等の権限を許可する。次にStart listeningまたはUse text onlyを選ぶ。アカウントやAPIキーなしで試す場合はSkip for nowを選び、「label Hello」と入力してEnterを押す手順も記載されている。

## 変更履歴

- 2026-12-16: 初回登録
