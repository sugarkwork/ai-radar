---
name: "Relay"
genre: "agent-framework"
url: "https://github.com/startup-engineer/relay"
repo: "startup-engineer/relay"
license: "unknown"
stars: 9
language: "Objective-C++"
created: "2026-12-24"
updated: "2026-12-25"
forks: 0
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1486
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/twryunosuke/status/2136402825047376285"]
fetched_at: "2026-12-25T11:15:56.911329+00:00"
---

# Relay

## 出来ること

- macOSデスクトップ音楽制作ホスト。AUv2楽器・エフェクト、MIDI入力、サンプル再生、最大32トラックのミキサー、シーケンサー、プロジェクト保存に対応。README記載の機能。

## 目的・背景

- READMEでは、プロデューサーとプログラムによる共同作業向けのローカル音声ホストと説明。ホスト型サービス、同梱プラグイン、マイク録音、ネットワークリスナーは含まない。

## 依存関係

- README記載: Xcode command-line tools、stable RustとCargo、Python 3、およびプロジェクトで使うプラグイン。macOSのAudio Units v2、Core Audio、Core MIDIを利用する。

## 実行条件

- macOS向け。チェックアウト内のRelay.appを起動し、CLIとアプリで.local/sessionを共有する。開発ビルドにはmake appを使用。プラグインやプロジェクトは信頼できるものだけ開くようREADMEに注意がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載: チェックアウト内のRelay.appをダブルクリックして起動。インストゥルメントを追加するには「+ Instrument」、サンプルには「+ Sample」を選ぶ。外部制御では互換デスクトップビルドに対して ./relay commands を実行してコマンド一覧を確認する。

## 変更履歴

- 2026-12-25: 初回登録
