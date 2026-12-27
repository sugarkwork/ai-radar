---
name: "Hookshot"
genre: "other"
url: "https://github.com/ItsNotRexed/Hookshot"
repo: "ItsNotRexed/Hookshot"
license: "GPL-3.0"
stars: 966
language: "C++"
created: "2026-11-20"
updated: "2026-12-18"
forks: 59
open_issues: 28
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 89325
archived: false
flags: ["unverified"]
risk_notes: "実験的プロジェクト。READMEでは対応ゲーム版は指定された1版のみで、他版は動作しないとしている。対応GPUや各地域での進行状況には制限・未解決問題がある。READMEはゲーム、キー、実行ファイルを配布せず、入手方法も説明しない。投稿文の「Switch 2リメイクのネイティブPC移植」「GTA 6 portのチームによる」といった説明のうち、後者は添付READMEで確認できず、プロジェクト自身の説明は静的再コンパイル。動作状況・機能の記載はREADMEの説明であり、独立検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124839128491573673"]
fetched_at: "2026-12-27T12:38:49.371349+00:00"
---

# Hookshot

## 出来ること

- READMEは、ゲームコードをCへ変換してWindows/Linux向けにコンパイルし、コンソールのシステムソフトウェアを再実装、Switch 2のグラフィックスをVulkanで再構築する静的再コンパイルと説明。高フレームレート設定、解像度・アップスケーリング・フレーム生成、操作設定、MOD、セーブ編集などの機能を列挙している。機能・互換性はREADME記載に基づく。

## 目的・背景

- 利用者自身が所有するゲームコピーからPC上で構築して遊ぶことを目的とする。READMEはプロジェクトをexperimentalとし、進行状況や不具合を掲載している。

## 依存関係

- READMEによると、ビルダーがコンパイラーやツールを同梱するため別途インストールは不要。ビルド時にインターネット接続が必要。

## 実行条件

- README記載の必要条件：指定ゲームプログラム0400486024DEC000、アップデートv131072、ビルドe0f3ccfa。64-bit Windows 10/11、またはglibc 2.35以上の64-bit Linux。CPUはAVX2。Vulkan 1.3とメッシュシェーダー対応GPUおよび最新ドライバーが必要で、READMEはNVIDIA GeForce RTX 20以降、AMD Radeon RX 6000以降、Intel Arcを挙げている。RAM 16 GB以上、ビルド中の空き容量約60 GBを案内。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順：最新リリースからHookshotBuilder.exeを取得して起動し、対応版の自分のゲームファイルを選択してビルダーで構築する。LinuxはAppImageを使う。READMEにはゲーム、キー、実行ファイルは含まれず、ゲームの取得方法も説明しないと明記されている。

## 変更履歴

- 2026-12-27: 初回登録
