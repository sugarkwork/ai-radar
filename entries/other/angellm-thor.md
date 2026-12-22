---
name: "Thor"
genre: "other"
url: "https://github.com/AngelLM/Thor"
repo: "AngelLM/Thor"
license: "CC-BY-SA-4.0"
stars: 1696
language: "unknown"
created: "2015-04-23"
updated: "2025-05-09"
forks: 283
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2857541
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:20:26.838381+00:00"
---

# Thor

## 出来ること

- 公式READMEでは、6自由度のロボットアームとして、G-codeによる制御とROS2連携を案内しています。README記載の仕様は、全高625 mm（エンドエフェクターなし）、最大可搬重量750 g（エンドエフェクター重量を含む）です。これらはREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは、教育、メイカー、ロボット愛好家向けに、手頃で利用しやすいオープンソースのロボットアームとして紹介しています。

## 依存関係

- READMEが挙げる設計・制御関連ソフトウェアはFreeCAD、KiCAD、GRBL、RRF、ROS2です。ROS2連携にはDockerを使う実装があると記載されています。

## 実行条件

- READMEでは、ステッピングモーター、DIY PCBまたは市販ボード、3Dプリント製ギア、GT2プーリーとベルトを挙げています。電子機器の選択によりファームウェア設定が異なるとしています。具体的なOSやバージョン要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内順は、公式ドキュメントで印刷・組立・電子機器・ファームウェアの手順を確認し、リポジトリ内のSTLファイルで部品を印刷し、部品表に沿ってハードウェアを用意、組み立てるというものです。その後、選択した電子機器に応じてファームウェアを設定し、Asgardでロボットを動かします。各工程の詳細はREADMEからリンクされた公式ドキュメントにあります。

## 変更履歴

- 2026-12-22: 初回登録
