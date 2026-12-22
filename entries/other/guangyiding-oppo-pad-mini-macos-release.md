---
name: "OPPO Pad Mini macOS Release"
genre: "other"
url: "https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release"
repo: "GuangYiDing/OPPO-Pad-Mini-macOS-Release"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEの導入手順リンク先の本文は今回の入力に含まれず、手順の詳細、実用性、再現性は未確認。READMEに列挙された機能・性能・互換性は独立検証されていない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
stars: 3275
forks: 491
open_issues: 18
size_kb: 56755
language: "C++"
created: "2026-12-16"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2135214241770619166"]
fetched_at: "2026-12-22T21:11:27.967276+00:00"
---

# OPPO Pad Mini macOS Release

## 出来ること

- READMEは、OPPO Pad Mini (OPD2515) 上でmacOSを起動するプロジェクトとして説明し、ゼロ書き込みのメモリ起動やAndroidとのデュアルブートを案内している。タッチ、スタイラス、画面回転などの対応もREADME上の作者の説明であり、独立確認はしていない。

## 目的・背景

- READMEは、タブレットでmacOSを利用することを掲げている。導入を案内する文書として、初回インストール、アップグレード、ビルド、起動、デュアルブートの各ガイドをリンクしている。

## 依存関係

- 入力に含まれるREADME本文から、必須依存関係は確認できない。

## 実行条件

- READMEは対象機種をOPPO Pad Mini (OPD2515) と記載している。対応条件や他機種での動作は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは日常起動についてAGENTS.mdを読み、scripts/check_prereqs.shで環境とGBL状態を確認後、scripts/boot_macos.shを使う手順を案内している。既定ではout/opd2515-stage6b.imgを起動し、--imageで別のイメージを指定できると記載。必要なイメージの準備や実機での再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
