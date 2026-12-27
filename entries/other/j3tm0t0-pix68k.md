---
name: "pix68k"
genre: "other"
url: "https://github.com/j3tm0t0/pix68k"
repo: "j3tm0t0/pix68k"
license: "GPL-3.0"
stars: 27
language: "C++"
created: "2026-11-15"
updated: "2026-12-27"
forks: 3
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 29
size_kb: 6059
archived: false
flags: ["unverified"]
risk_notes: "投稿者は、ふろっぴU君対応はベータで実物未確認と説明している。添付READMEではこの対応を確認できないため、対応状況は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/j3tm0t0/status/2124754861204095161"]
fetched_at: "2026-12-27T08:53:01.293320+00:00"
---

# pix68k

## 出来ること

- Sharp X68000をRaspberry Pi上でOSなしのベアメタル環境で動かすエミュレータ。READMEにはX68000、X68030、060turboの構成、フロッピー・SASI/SCSIハードディスク・CD-ROM、OPM/ADPCM音声などの対応が記載されている。macOSとLinux向けのSDL2ホスト版も開発・試験用として案内されている。

## 目的・背景

- Raspberry Pi上でX68000環境を動かすプロジェクト。低レベル部分にはCircleを使用するとREADMEに記載されている。

## 依存関係

- ベアメタル版はCircleを利用する。ホスト版はSDL2を使用する。

## 実行条件

- README記載の対応環境はRaspberry Pi 2/3/4/400/5。Pi 2は68000機種のみ。QEMUのraspi3bも試験用として記載されている。ベアメタル起動にはFAT32、MBRの第1パーティションを使ったSDカードが案内されている。IPL ROM、CGROM、ディスクイメージは同梱されず、自分で用意する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesからpix68kのZIPを取得し、展開した内容をFAT32形式のSDカードのルートへコピーする。SDカードのpix68k/フォルダに必要なROMとディスクイメージを置き、Raspberry Piに挿してHDMIモニタとUSBキーボードを接続して起動する。

## 変更履歴

- 2026-12-27: 初回登録
