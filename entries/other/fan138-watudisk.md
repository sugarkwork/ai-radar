---
name: "WatuDisk（挖兔硬盘精灵）"
genre: "other"
url: "https://github.com/fan138/WatuDisk"
repo: "fan138/WatuDisk"
license: "GPL-3.0"
stars: 146
language: "Python"
created: "2026-09-24"
updated: "2026-11-11"
forks: 12
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 3262
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2136606667101880373"]
fetched_at: "2026-12-26T11:24:17.889194+00:00"
---

# WatuDisk（挖兔硬盘精灵）

## 出来ること

- READMEによると、SATA SMART属性やNVMe健康ログの確認、通電時間・累計書き込み量・残寿命・温度などの表示、読み取り専用の盤面スキャン、健康状態の色分け警告、ローカルHTMLレポート出力に対応します。README記載の機能であり、ここでは独立した動作確認を行っていません。

## 目的・背景

- ディスクの健康状態を確認し、故障の兆候を把握するためのWindows用ツールとしてREADMEで紹介されています。SMART情報に加えて、読み取りが遅い領域や読み取れない領域を盤面スキャンで確認する設計です。

## 依存関係

- 配布版はPythonのインストール不要とREADMEに記載されています。開発環境としてPython 3.8.6以上、PySide6 6.6.3.1、パッケージングにPyInstaller 3.6が記載されています。

## 実行条件

- README記載の対象OSはWindows 10 / 11（x64）です。完全なSMART情報の読み取りには管理者権限が必要で、権限がない場合は一部の検査項目が制限されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub ReleasesなどからWatuDiskSpriteV1.2.3.zipを取得して展開し、WatuDiskSprite.exeを起動します。起動時に全ディスクを検査できます。盤面スキャンは対象ディスクを選び、快速抽樣または全盤逐块を選択して開始します。

## 変更履歴

- 2026-12-26: 初回登録
