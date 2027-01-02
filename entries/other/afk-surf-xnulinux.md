---
name: "xnulinux"
genre: "other"
url: "https://github.com/AFK-surf/xnulinux"
repo: "AFK-surf/xnulinux"
license: "unknown"
stars: 7074
language: "C"
created: "2026-11-20"
updated: "2026-12-27"
forks: 439
open_issues: 87
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 4056
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作状況はプロジェクト作者の報告で、独立した実機検証ではない。READMEの提示範囲ではライセンス条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2130126467145056556"]
fetched_at: "2027-01-02T04:54:27.737958+00:00"
---

# xnulinux

## 出来ること

- READMEによると、XNUを`xnu.ko`として未改変のarm64 Linuxカーネル内で動かし、macOSとLinuxのプロセスを同じCPU上で実行する。作者はmacOS 27のデスクトップ、Finder、Safari等の起動を報告している。GPUブリッジはMetalからVulkan、Mesaを経由し、対応バックエンドがない場合はCPU描画へフォールバックすると説明されている。

## 目的・背景

- ハイパーバイザーを介さず、LinuxカーネルをホストとしてXNUとmacOSユーザー空間を動かすプロジェクト。Linux側の`fki.ko`がメモリ、タイマー、ファイル、ネットワーク、GPUなどを提供する構成。

## 依存関係

- README記載のビルドにはarm64 Linuxホストと、システムディスク作成およびGPU部分のビルドに使うXcode搭載Macが必要。macOS 27のインストール済み環境も必要で、Appleのバイナリやシステムディスクはリポジトリに含まれず、利用者自身のインストールから用意する。

## 実行条件

- arm64 Linux、PAC（FEAT_PAuth）、4 KiBページ、48-bit仮想アドレス、TCR2_EL1.PIE無効、RAM 16 GB以上（うち8 GBをXNU用に確保）が要件として記載されている。動作確認環境としてApple Silicon Mac上のarm64 Linux VM（krunkitまたはtart）とNVIDIA DGX Sparkが挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある概要では、arm64 Linuxホストで`scripts/vm-xnu-build.sh`を一度実行してツールチェーンとXNUをビルドし、続いて`scripts/vm-xnu-rebuild.sh`でパッチ適用済みカーネルとkextsをビルドする。カーネルコレクションのリンクにはmacOS 27.3由来のkernelcacheが必要とされる。提示されたREADME範囲には実行・起動手順の全体は含まれていない。

## 変更履歴

- 2027-01-02: 初回登録
