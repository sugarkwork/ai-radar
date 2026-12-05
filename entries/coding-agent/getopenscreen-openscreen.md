---
name: "OpenScreen"
genre: "coding-agent"
url: "https://github.com/getopenscreen/openscreen"
repo: "getopenscreen/openscreen"
license: "MIT"
stars: 8105
language: "TypeScript"
created: "2026-03-14"
updated: "2026-11-25"
forks: 546
open_issues: 82
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 290001
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/EasonZHANGZZC/status/2125771525483815410"]
fetched_at: "2026-11-26T06:12:45.391854+00:00"
---

# OpenScreen

> 出典の確認日時: 2026-11-26 06:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画面や特定ウィンドウを録画し、マイク・システム音声、ウェブカメラ、ズーム、字幕、注釈、背景、速度調整などを編集してMP4またはGIFに書き出せます。READMEによると、字幕の音声認識は端末内で動作し、オフラインでも利用できます。AI編集アシスタントはチャットで編集指示を受け付け、Claude、OpenAI、Geminiなどのキーを利用者が設定します。CLIではヘッドレス録画、プロジェクトJSONの編集、書き出しが可能です。

## 目的・背景

- READMEでは、画面録画を製品デモや操作案内として仕上げる無料・オープンソースのデスクトップアプリと説明されています。個人・商用利用は無料と作者が述べています。プロジェクト形式やCLIに破壊的変更を含む変更が起こりうる開発中のプロジェクトとも記載されています。

## 依存関係

- AI編集アシスタントの利用には、利用者が用意する対応プロバイダーのAPIキーが必要です。READMEではキー連携は初期状態で有効化されていないと説明されています。LinuxのWayland画面キャプチャにはxdg-desktop-portalとPipeWire、システム音声にはPipeWireが必要と記載されています。

## 実行条件

- README記載の要件は、Windows 1903以降、macOS 13以降、Linuxです。LinuxのX11キャプチャは画面共有ポータルなしで利用でき、Waylandではxdg-desktop-portalとPipeWireが必要です。メモリは8 GB以上、16 GB推奨です。録画・書き出しはGPUを利用し、対応GPU機能がない場合はCPUにフォールバックすると説明されています。

対応言語: README記載の対応言語: Arabic, Czech, English, Spanish, French, German, Italian, Japanese, Korean, Dutch, Polish, Portuguese (Brazil), Russian, Turkish, Vietnamese, Simplified Chinese, Traditional Chinese。（出典: https://github.com/getopenscreen/openscreen）
日本語対応: READMEは日本語を対応言語として列挙しています。これはアプリの対応言語としての記載であり、個別機能（音声認識・字幕翻訳・AI編集など）の日本語対応範囲はこのREADMEだけでは特定できません。（出典: https://github.com/getopenscreen/openscreen）

## 最短手順

- GUI利用は、OSに応じてREADME記載の推奨配布経路からインストールします。macOSは `brew install --cask openscreen` またはGitHub ReleasesのDMGから導入し、初回起動時に画面収録とアクセシビリティの権限を許可します。CLIの例は `openscreen record --duration 20 --project demo.openscreen --json` と `openscreen export demo.openscreen -o demo.mp4 --json` です。

## 変更履歴

- 2026-12-05: 初回登録
