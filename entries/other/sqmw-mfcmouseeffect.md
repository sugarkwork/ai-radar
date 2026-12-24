---
name: "MFCMouseEffect"
genre: "other"
url: "https://github.com/sqmw/MFCMouseEffect"
repo: "sqmw/MFCMouseEffect"
license: "MIT"
stars: 908
language: "C++"
created: "2026-01-22"
updated: "2026-07-26"
forks: 58
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 27746
archived: false
flags: ["unverified"]
risk_notes: "READMEは入力フィードバック機能とWindows/macOS/Linux対応を掲げていますが、掲載内容から各機能の実用性や全OSでの対応範囲は独立確認できません。READMEではWindows 10+を安定主線、macOSを主開発線、Linuxを追従線としています。macOSはAccessibilityおよびInput Monitoring権限が必要との記載があります。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:50:25.789614+00:00"
---

# MFCMouseEffect

## 出来ること

- READMEでは、クリック・ドラッグ・スクロール等のデスクトップ入力を視覚化するツールとして紹介されています。クリック、カーソルの粒子軌跡、スクロール、長押し、ホバーの効果、キーボード・マウス入力の表示、入力をショートカットやURL等へ割り当てる自動化機能を説明しています。WASMで独自の効果やインジケーターを作る拡張機能も記載されています。これらはREADMEの説明であり、独立した動作検証結果ではありません。

## 目的・背景

- READMEは、画面録画・チュートリアル・配信で入力を見やすくする用途や、C++ホストにWASM拡張を導入したい開発者を想定用途として挙げています。

## 依存関係

- README抜粋から、全プラットフォームに共通する依存関係は確認できません。

## 実行条件

- README記載のプラットフォームはWindows 10以降、macOS、Linuxです。WindowsはVisual Studio 2026でソリューションを開いてRelease/x64でビルドする方法を掲載。macOSはmakeまたはmfxコマンドによるビルド・実行方法を掲載し、グローバル入力の捕捉にはAccessibilityおよびInput Monitoring権限が必要としています。Linuxは追従線と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではVisual Studio 2026でMFCMouseEffect.slnxを開き、Release | x64でビルド・実行する方法がREADMEに記載されています。macOSでは `make build`、実行には `./mfx run` が案内されています。

## 変更履歴

- 2026-12-24: 初回登録
