---
name: "WindowsiOS"
genre: "other"
url: "https://github.com/ammaarreshi/WindowsiOS"
repo: "ammaarreshi/WindowsiOS"
license: "GPL-2.0"
stars: 576
language: "C"
created: "2026-11-08"
updated: "2026-11-12"
forks: 109
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 1700
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張は独立に検証していない。提示されたREADME本文は途中で切れており、最短手順や必要な実行条件の全容は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131636416681558469"]
fetched_at: "2026-12-27T11:42:09.207548+00:00"
---

# WindowsiOS

## 出来ること

- READMEは、非脱獄のiOS端末上でWindows 11 24H2 ARM64を動かし、EdgeやARM64アプリ、Prismによるx86-64アプリの実行、音声、ネットワークを扱う構成だと説明している。これらはREADME上の作者の主張であり、独立した実機検証結果としては確認していない。

## 目的・背景

- READMEによると、iOSで利用できるハードウェア仮想化に制約があるため、ARM64動的バイナリ変換とソフトウェアMMUを組み合わせ、Windows NT ARM64に必要な4 KBページやASID処理などに対応することを目指したプロジェクト。

## 依存関係

- READMEには、EDK2 ArmVirtQemu UEFI、libslirp、VirtIO-Net用NetKVMドライバーなどの利用が記載されている。依存物の取得や全依存関係の一覧は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEは、iOS 26/27の折りたたみiPhone Duo（iPhone19,4、A20 Pro）での動作を作者が確認したと記載している。対応端末全体、OSの最低要件、導入に必要な手順は、提示された本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には、導入・起動の手順が揃っていないため記載できない。

## 変更履歴

- 2026-12-27: 初回登録
