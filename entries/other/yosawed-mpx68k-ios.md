---
name: "MPX68K for iOS"
genre: "other"
url: "https://github.com/YosAwed/MPX68K-iOS"
flags: ["unverified"]
risk_notes: "実機動作と再現性は未検証。ROMには個別の利用制限がある。README抜粋ではプロジェクト全体のライセンスを確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "YosAwed/MPX68K-iOS"
stars: 3
forks: 2
open_issues: 0
size_kb: 39464
language: "C"
created: "2026-09-25"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Awed_Urshy/status/2133519889759654326"]
fetched_at: "2026-12-25T04:52:53.315603+00:00"
---

# MPX68K for iOS

## 出来ること

- px68kとMusashiのCPUコアを利用したX68000エミュレーション。作者によれば、フロッピーとHDDのイメージ、タッチ操作、外部キーボード・ゲームコントローラー、FM・ADPCM音声に対応する。ROMを別途用意すれば内部MIDI音源も選択できる。

## 目的・背景

- X68000環境をiPhone・iPadで利用するための移植。UIKit、SpriteKit、SwiftによるネイティブUIを採用。READMEには画面配置、仮想コントローラー、音源モニターの仕様も記載されている。

## 依存関係

- エミュレーションにはpx68kとMusashiを使用。内部MT-32/CM-32L音源はMuntのlibmt32emuを使用する。起動には対応するIPL-ROMが必要。ROMは同梱されず、内部MIDI音源にも別途ROMが必要。

## 実行条件

- arm64のiPhoneまたはiPadとiOS/iPadOS 17.0以降が必要とされる。ソースビルドにはMacとXcode 27.1以降、iOS 27.1以降のSDKを指定。READMEによればiOS 27.0 SDKではDuo向け配置とヒンジ機能が含まれない。実機へのインストールにはApple Developerアカウントによる署名が必要な場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、MPX68K iOS.xcodeprojをXcodeで開く。
2. MPX68K iOSスキームとシミュレーターまたは接続端末を選び、ビルドして起動する。
3. 利用権限のあるIPL-ROMを初回起動時に選択する。CGROMは省略可能とREADMEに記載されている。
4. FilesのMPX68Kフォルダーにディスクイメージを置くか、アプリのディスクメニューからOther Locations…で読み込む。

## 変更履歴

- 2026-12-25: 初回登録
