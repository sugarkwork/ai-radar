---
name: "strata-relic"
genre: "model-serving"
url: "https://github.com/KyokoTanaami/strata-relic"
repo: "KyokoTanaami/strata-relic"
license: "MIT"
stars: 26
language: "unknown"
created: "2026-12-26"
updated: "2026-12-28"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1578
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADME作者の報告で、独立した再測定ではない。README自身が、掲載する比較の一部は異なるビルドで測定されたと説明している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137386500585292129"]
fetched_at: "2026-12-28T06:11:35.733531+00:00"
---

# strata-relic

## 出来ること

- READMEによると、VRAM・システムRAM・SATA SSDを使ってQwen4-35B-A3Bを推論するためのStrataカスタムCUDA fork。Windows向け実行ZIP、Linux向けソースビルド資料、起動設定例、パッチ、ベンチマーク資料を含む。Windows ZIPの推論エンジンはstdin/stdoutのtoken-IDプロトコルを使い、内蔵ブラウザーUIやHTTPサーバーはない。

## 目的・背景

- READMEは、大きなモデルの一部を各トークン生成時に使う前提で、エキスパート、Engram行、投機トークンが不足する際の処理をパッチで効率化すると説明している。

## 依存関係

- READMEには、Windows版はAVX2対応CPUとCUDA 13対応のNVIDIAドライバーが必要とある。Linux版はソースからビルドする案内があるが、依存パッケージの全一覧は添付README本文から確認できない。

## 実行条件

- Windowsは配布ZIPを書き込み可能なフォルダーに展開し、launch.cmdを実行する。README記載のGPU対象はRTX 20/30/40/50シリーズ（SM 75〜120 + PTX）。Linuxはソースビルド。別モデルや量子化設定はベストエフォートで、READMEはQwen4-35B-A3B以外をベンチマークしていないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADME記載のv0.1.0 ZIPを取得・展開し、launch.cmdを起動して既存GGUFを使う設定、モデル等を自動取得する設定、または他のGGUF向け設定を選ぶ。READY表示後はZIP内のREADME_WINDOWS.txtにあるstdin/stdoutプロトコルの例に従う。自動取得設定には48 GBの空き容量が必要と記載。Linuxの手順はpatches/LINUX.mdを参照。

## 変更履歴

- 2026-12-28: 初回登録
