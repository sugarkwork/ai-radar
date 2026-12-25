---
name: "MPX68K"
genre: "other"
url: "https://github.com/YosAwed/MPX68K"
flags: ["unverified"]
risk_notes: "ROMは同梱されず、取得・利用にはROMごとのライセンス確認が必要。添付READMEはROM license節の途中で終わっているため、リポジトリ全体のライセンス条件は確認できない。投稿にあるbuild 964の個別改善内容は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "YosAwed/MPX68K"
stars: 28
forks: 7
open_issues: 0
size_kb: 38117
language: "C"
created: "2025-07-11"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Awed_Urshy/status/2136264348763128277"]
fetched_at: "2026-12-25T04:39:42.743661+00:00"
---

# MPX68K

## 出来ること

- Sharp X68000のCPU・音源・画面・I/Oをエミュレートする。フロッピーとHDDのイメージ、外部MIDIまたは自分のROMを使う内部SC-55、CRT表示設定、スクリーンショットのPNG保存、音声付きMOV録画に対応するとREADMEは説明している。

## 目的・背景

- px68k系のエミュレーションコードをmacOS向けに展開し、CのコアとSwiftUI・SpriteKitを組み合わせた実装。Apple SiliconとIntel Macを対象とする。

## 依存関係

- ROMファイルは別途必要。IPLROM.DATまたはXEIJROM.DATを使用し、文字ROMはMacのフォントから代替生成できる。内部SC-55を使う場合は自身のROMダンプが必要。ビルド時の依存パッケージは添付READMEでは不明。

## 実行条件

- macOS 12.0以降、Apple SiliconまたはIntel Mac、RAM 4GB以上、ROMとディスクイメージ用に空き容量1GB。SCSI起動には外部SCSI ROMが必要。内部SCSI ROMは非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 初回起動時にIPLROM.DATなどを選択する。IPLROM.DATがない場合、起動画面の「ダウンロード」から取得する方法も記載されている。ライセンスに同意すると保存される。ディスクイメージはFinderのダブルクリック、ドラッグ＆ドロップ、開くパネルから読み込める。録画はShift-Command-Rで開始する。

## 変更履歴

- 2026-12-25: 初回登録
