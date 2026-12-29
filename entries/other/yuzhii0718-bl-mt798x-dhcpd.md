---
name: "bl-mt798x-dhcpd"
genre: "other"
url: "https://github.com/Yuzhii0718/bl-mt798x-dhcpd"
repo: "Yuzhii0718/bl-mt798x-dhcpd"
flags: ["unverified"]
risk_notes: "カスタムBootloaderの書き込みやARMPLL周波数の変更には起動不能などの危険があるとREADMEが警告している。対象機器での実用性・再現性は独立確認していない。READMEではUBI variantsは非対応とし、移行先を別リポジトリとしている。"
stars: 611
forks: 341
open_issues: 8
size_kb: 83267
language: "C"
created: "2025-04-08"
updated: "2026-12-16"
archived: false
license: "GPL-2.0"
commits_30d: 31
commits_90d: 39
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/bkdgiffug/status/2130408576061743427"]
fetched_at: "2026-12-28T23:57:21.576433+00:00"
---

# bl-mt798x-dhcpd

## 出来ること

- READMEによると、MT798x向けU-BootにDHCPDとFailsafe Web UIを追加し、システム情報表示、バックアップ取得、Web terminal、環境変数管理、Flash editor、UBI volume managementなどを提供する。GitHub Actionsでビルドでき、通常版・オーバークロック版BL2を生成できる。

## 目的・背景

- hanwckfのU-Bootを基にYuzhiiが改変したプロジェクト。READMEはU-Boot 2025の追加機能としてWeb UIの各種管理機能を挙げている。

## 依存関係

- README記載のビルド準備パッケージはgcc-aarch64-linux-gnu、build-essential、flex、bison、libssl-dev、device-tree-compiler、qemu-user-static、nodejs、npm。armv7l向けにはgcc-arm-linux-gnueabiも必要。GPT生成にはPython 2.7関連パッケージ、GPTレイアウト描画にはPillowを使う。

## 実行条件

- READMEにはUbuntu系のaptでビルド依存パッケージを導入する例がある。ビルド時はmake menuconfigで設定し、makeまたはmake allを実行する。対象SoC、ボード、ファームウェアのパーティション構成に合わせてVERSION、BOARD、VARIANT等を選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、依存パッケージを導入後、make menuconfigで設定してmakeを実行する。特定ボードは例としてmake BOARD=sn_r1、全ボードはmake all、利用可能ボード一覧はmake boards VERSION=2025で確認できる。GitHub Actionsを使う場合は自分のアカウントへforkしてActionsからビルドする。

## 変更履歴

- 2026-12-29: 初回登録
