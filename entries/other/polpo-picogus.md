---
name: "PicoGUS"
genre: "other"
url: "https://github.com/polpo/picogus"
repo: "polpo/picogus"
license: "unknown"
stars: 806
language: "C"
created: "2022-08-28"
updated: "2026-11-22"
forks: 74
open_issues: 88
commits_30d: 64
commit_cadence: "daily"
commits_90d: 64
size_kb: 43943
archived: false
flags: ["unverified"]
risk_notes: "READMEでは現状を「perpetual beta」と説明し、ハードウェアやエミュレーションの制約により完全な互換性は保証されず、作業継続中としている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119671328253120547"]
fetched_at: "2026-11-23T07:12:50.305143+00:00"
---

# PicoGUS

> 出典の確認日時: 2026-11-23 07:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Raspberry Pi PicoのRP2040マイコンでISAサウンドカードとCD-ROMドライブをエミュレートする。Gravis Ultrasound、Sound Blaster 16 / Sound Blaster Pro 2（OPL3）、AdLib（OPL2）、MPU-401（intelligent modeを含む）、Tandy 3-voice、CMS/Game Blaster、ゲームポート・ジョイスティック、Panasonic/MKE CD-ROMを対象としている。作者はGUS対応ゲームのサポートを「very good to excellent」と述べているが、互換性はREADME記載の一覧を参照。

## 目的・背景

- GUS（Gravis Ultrasound）を主な焦点とする、レトロDOS PC向けのエミュレーションプロジェクト。作者はdemoscene向けの利用に重点を置いていると説明している。READMEでは継続的なベータ版であり、互換性向上のためにテスト可能なPC環境への協力を募っている。

## 依存関係

- READMEのクレジットにはRaspberry Pi Pico C/C++ SDK、pico-extrasのpico_audio_i2s、TinyUSB、FatFSなどが挙げられている。

## 実行条件

- Raspberry Pi PicoのRP2040を使うISAカードとしての構成が示されている。既製品を購入する方法と、自作する場合のビルドガイドがREADMEから案内されている。DIY向けv1.1.1ハードウェアにはリセット関連の既知問題があり、READMEは将来のv1.2で修正予定と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既製品を入手する場合はREADME記載の販売元を確認する。自作する場合はREADMEからBuild your PicoGUSガイドへ進み、組み立て後はConfiguring and using your PicoGUSガイドに従って設定する。対応状況は互換性一覧で確認する。

## 変更履歴

- 2026-12-05: 初回登録
