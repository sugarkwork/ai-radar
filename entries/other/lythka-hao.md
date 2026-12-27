---
name: "hao-patcher"
genre: "other"
url: "https://github.com/lythka/hao"
repo: "lythka/hao"
license: "MIT"
stars: 405
language: "C"
created: "2026-11-10"
updated: "2026-12-25"
forks: 43
open_issues: 69
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26515
archived: false
flags: ["unverified"]
risk_notes: "開発者プレビューで、READMEが開発・テスト済みとする対象はMacBookPro9,2のみ。他のIntel Macは未テストで、汎用イメージもこのリリースでは動作未確認。専用のテスト用Macでの利用をREADMEが指定し、インストール時は対象ディスク全体が上書きされる。セキュリティ機能の一部が無効化または緩和され、hao-runtimeの実験的なバイナリ変換はプログラムのクラッシュやデータ損傷を起こす可能性がある。投稿にあるARMソフトの速度がネイティブの1/2〜1/3という数値はREADMEで確認できないため記載しない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131546071486628183"]
fetched_at: "2026-12-27T14:02:43.825268+00:00"
---

# hao-patcher

## 出来ること

- READMEによると、macOS 27.2.1（26B131）の開発者プレビューを、2012年13インチMacBook Pro（MacBookPro9,2、Ivy Bridge、Intel HD 4000）で動かすためのパッチャー。READMEは同機種でMetalのアクセラレーション、YouTubeの1080pハードウェア動画デコード、Wi-Fi、Bluetooth、音声、トラックパッド、明るさキー、Safari、マップの3D建物などが動作すると報告している。これらは作者側のテスト報告であり、独立した実測ではない。

## 目的・背景

- macOS 27はIntel Macをサポートしないため、macOS 27のSystem/DataにmacOS 26由来のIntelカーネル拡張・ドライバー・ブートファイル、OpenCore Legacy Patcherの旧ハードウェア対応、互換性修正、ARM専用プログラムをIntel CPUで動かすhao-runtimeを組み合わせる構成。READMEでは開発者プレビューとして、内容を失ってもよい専用テスト用Macでの利用を指定している。

## 依存関係

- READMEのインストール手順は、ビルド用Macで配布されるツールを実行する方式で、clone、Xcode、Pythonのインストールは不要と説明している。ビルド用MacはIntelまたはApple silicon、macOS 13以降。必要な環境と容量は導入方式によって異なる。

## 実行条件

- READMEで開発・テスト済みとされる対象はMacBook Pro 13インチ Mid 2012（MacBookPro9,2）。対象Macには110 GB以上の内蔵ディスクが必要で、インストール時に消去される。ビルド用MacからEthernet経由で導入する方式、または64 GB以上のUSBドライブを使う方式が記載されている。別のMacやPCは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のUSB方式では、macOS 13以降のMacでTerminalを開き、`curl -fsSL https://github.com/lythka/hao-patcher/releases/latest/download/hao | sh`を実行する。MacBook ProとUSBドライブを選び、確認してパスワードを入力する。作成にはダウンロード後約25分、約48 GBのダウンロードが必要とREADMEにある。作成したUSBを対象Macに挿し、起動時にOptionを押してEFI Bootを選び、内蔵ディスクを指定する。対象ディスクは消去される。

## 変更履歴

- 2026-12-27: 初回登録
