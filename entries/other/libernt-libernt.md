---
name: "LiberNT"
genre: "other"
url: "https://github.com/LiberNT/LiberNT"
repo: "LiberNT/LiberNT"
license: "GPL-3.0"
stars: 3237
language: "C"
created: "2026-05-04"
updated: "2026-12-26"
forks: 243
open_issues: 761
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1053474
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発中のプレリリースで、依存するPCではなく仮想マシンまたは予備機で試すよう案内しています。Windows 11互換性や普段使うWindowsソフトの動作は、READMEの記載だけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136728217696546923"]
fetched_at: "2026-12-26T10:05:29.658461+00:00"
---

# LiberNT

## 出来ること

- amd64、arm64、riscv64を主な対象とするNT系OSプロジェクトです。READMEではUEFI起動、PCIe・USB・ストレージ関連、Raspberry Piなどのボード対応、NTFSへのインストール機能を説明しています。Mesaを使うグラフィックスドライバーモデルや、FEXを使うArm上のWoW64はビルド時に選べる機能として記載されています。

## 目的・背景

- NTアーキテクチャを基盤に、Windows 11との互換性を目指す無料のOSとして説明されています。READMEは互換性を目標として掲げていますが、任意のWindowsソフトが動作することを保証する記述ではありません。

## 依存関係

- ソースからのビルドにはGit、CMake、Ninja、ホスト側のC/C++コンパイラーが必要とREADMEにあります。追加のクロスビルドツールチェーンとしてRosBEを導入します。

## 実行条件

- READMEはamd64、arm64、riscv64を主な64ビット対象として説明し、対応プラットフォーム表にはi386も掲載しています。プレリリースのため、仮想マシンまたは予備機での試用を案内しています。

対応言語: READMEの表示言語として英語、中国語、フランス語、スペイン語、日本語、アラビア語、ウクライナ語の翻訳リンクがある。OSの入力・出力言語対応は不明。（出典: https://github.com/LiberNT/LiberNT）
日本語対応: READMEには日本語翻訳へのリンクがある。OSの日本語UIや日本語入出力への対応は、この記載からは確認できない。（出典: https://github.com/LiberNT/LiberNT）

## 最短手順

- 公式ダウンロードページまたはGitHub Releasesから対象アーキテクチャのISOか、インストール済みディスクイメージを入手します。仮想マシンで起動するか、ISOから起動してLiberNT Setupの案内に従います。ソースビルドはREADME記載のRosBE導入後に進めます。

## 変更履歴

- 2026-12-26: 初回登録
