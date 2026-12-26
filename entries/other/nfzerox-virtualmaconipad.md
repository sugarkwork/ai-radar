---
name: "Virtual Mac on iPad"
genre: "other"
url: "https://github.com/nfzerox/VirtualMacOniPad"
repo: "nfzerox/VirtualMacOniPad"
flags: ["unverified"]
risk_notes: "動作や性能は作者のREADME上の説明で、独立した実機検証は確認していない。Final Cut ProやOpenGL/OpenCLの加速条件はmacOS 14 Sonoma以降と記載されている。"
stars: 2215
forks: 120
open_issues: 34
size_kb: 25408
language: "Objective-C"
created: "2026-08-03"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2123966376700445095"]
fetched_at: "2026-12-26T06:58:21.290661+00:00"
---

# Virtual Mac on iPad

## 出来ること

- 作者のREADMEでは、対応iPad上でmacOSを仮想化し、Xcode、Terminal、Final Cut Pro、Logic Proなどを端末上で実行できると説明している。Metal加速に対応し、Final Cut ProおよびOpenGL/OpenCL加速にはmacOS 14 Sonoma以降が必要とのこと。これらの機能・性能はREADMEの記述であり、独立検証は未確認。

## 目的・背景

- iPad上でmacOSを動かすことを目指すコミュニティプロジェクト。READMEはAppleのmacOS仮想化スタックの抽出・改変版を利用すると説明している。

## 依存関係

- README記載の導入には対応iPadの脱獄、SileoへのプロジェクトのCydiaリポジトリ追加、Virtual Macパッケージのインストールが必要。

## 実行条件

- iPad Pro（M1またはM2）またはiPad Air（M1）で、iPadOS 14から16.3.1までが対象。READMEではiPad Proの1 TBまたは2 TBモデルはRAM 16 GBで、より良い性能・体験を得られるとしている。iPhone 14 ProおよびiPhone 14 Pro MaxのiOS 16から16.3.1も対応機種として記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応機種を脱獄する。READMEはiPadOS 15〜16.3.1向けにDopamine、14〜14.8.1向けにTaurineの手順を案内している。2. Sileoに `https://nfzerox.github.io/cydia/` を追加し、Virtual Macを検索してインストールする。

## 変更履歴

- 2026-12-26: 初回登録
