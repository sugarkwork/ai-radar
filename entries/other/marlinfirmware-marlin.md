---
name: "Marlin 3D Printer Firmware"
genre: "other"
url: "https://github.com/MarlinFirmware/Marlin"
repo: "MarlinFirmware/Marlin"
license: "GPL-3.0"
stars: 17685
language: "C++"
created: "2011-08-13"
updated: "2026-11-25"
forks: 19708
open_issues: 687
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 266486
archived: false
flags: ["unverified"]
risk_notes: "READMEではこの2.1 Bugfix Branchを「Not for production use. Use with caution!」と説明している。対象ハードウェア用の設定ファイルと互換性のあるブランチが必要。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119777022058856564"]
fetched_at: "2026-11-25T01:16:54.218908+00:00"
---

# Marlin 3D Printer Firmware

> 出典の確認日時: 2026-11-25 01:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Marlinは3Dプリンター向けファームウェア。READMEでは、32-bit ARMおよび8-bit AVRボードへの対応、最大9軸の協調動作、最大8台のエクストルーダー対応を説明している。

## 目的・背景

- 単一のコードベースで複数のハードウェアを支援し、コミュニティが共有する機能や改善を幅広い3Dプリンターで利用できるようにすることを目指している。

## 依存関係

- READMEはPlatformIO IDE拡張を推奨し、Visual Studio CodeのAuto Build Marlin拡張、VS Code devcontainer、Arduino IDEによるビルド方法も案内している。

## 実行条件

- ビルド前に対象マシンのハードウェアに合った設定が必要。MarlinFirmware/Configurationsから設定を選び、ファームウェアと互換性のあるブランチを使用する。README記載の2.1 Bugfix Branchは本番利用向けではないとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象ハードウェア用の互換設定をConfigurationsから入手し、READMEが案内するVisual Studio CodeとPlatformIO IDE拡張、またはAuto Build Marlin拡張でビルド・アップロードする。

## 変更履歴

- 2026-12-05: 初回登録
