---
name: "TapDrop"
genre: "other"
url: "https://github.com/0x1p0/TapDrop"
repo: "0x1p0/TapDrop"
license: "MIT"
stars: 49
language: "Kotlin"
created: "2026-11-05"
updated: "2026-11-19"
forks: 10
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 77
size_kb: 176114
archived: false
flags: ["unverified"]
risk_notes: "READMEはmacOS 15以降、Apple silicon搭載Mac（ノッチまたはNFCステッカー）とAndroid 13以降を要件として掲げている。これらの機能・暗号化・動作に関する記述は作者の説明であり、独立検証は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2123283879477805058"]
fetched_at: "2026-12-24T18:01:22.366979+00:00"
---

# TapDrop

## 出来ること

- AndroidとMac間で、画面上のページ、PDF、写真、動画、テキストなどを送信できるとREADMEは説明している。AndroidとMacの共有シート、共有クリップボード、ワンタイムコード、アプリごとの送信方法設定にも対応するとしている。転送は同一Wi-Fi上で行い、エンドツーエンド暗号化されるとの説明もある。

## 目的・背景

- READMEは、AndroidとMac間のAirDrop風ファイル共有を目的として掲げている。

## 依存関係

- README抜粋から依存ライブラリは確認できない。

## 実行条件

- README記載の要件はmacOS 15以降、Apple silicon搭載Mac、およびAndroid 13以降。ノッチのないMacではNFCステッカーを利用する方法が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Mac用DMGとAndroid用APKをリリースページから入手してインストールする。
2. Androidで送りたい内容を開き、画面上端をMacのノッチに向けて約0.5秒タップし、端末が振動するまで保持する。
3. ノッチがない場合はNTAG213またはNTAG215ステッカーを用意し、Androidの「Settings → NFC sticker」でMac情報を書き込んでMacまたは机に貼る。

## 変更履歴

- 2026-12-24: 初回登録
