---
name: "Lithium"
genre: "other"
url: "https://github.com/BerkZerker/Lithium-Voxel-Engine"
repo: "BerkZerker/Lithium-Voxel-Engine"
license: "Apache-2.0"
stars: 64
language: "Rust"
created: "2026-12-07"
updated: "2026-12-07"
forks: 13
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 32860
archived: false
flags: ["unverified"]
risk_notes: "機能や性能の説明は公式READMEの記述で、独立した実機検証は未確認。READMEによるとpre-1.0で、API・セーブ形式・コンテンツパック形式は予告なく変更される。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130663772952137971"]
fetched_at: "2026-12-28T11:48:11.027281+00:00"
---

# Lithium

## 出来ること

- 公式READMEは、GPU上で画素ごとにレイを飛ばしてボクセルを描画するエンジンと説明している。ボクセル幅は6.25 cm、ワールドはプレイヤーの周囲ほぼ2 kmまでストリーミングすると記載。地形生成、編集、破壊、水、火、セーブ、リプレイ、マルチプレイなどもREADMEに挙げられている。これらはREADME上の機能説明であり、独立した動作確認は未実施。

## 目的・背景

- ゲームをTOML形式のコンテンツパックと、必要に応じたRustコードで構成するボクセルエンジン。READMEでは、変更を決定的なコマンド経路に通し、保存・再生・ネットワーク同期に用いる設計としている。

## 依存関係

- README記載のビルド要件はRust 1.95以降。LinuxではALSAヘッダー（libasound2-dev）が必要。描画にはVulkan、MetalまたはDX12対応GPUが必要。

## 実行条件

- Linux（Vulkan）、macOS（Metal、Apple Siliconを含む）、Windows（VulkanまたはDX12）に対応するとREADMEに記載。GPUはstorage buffer bindingを少なくとも920 MB扱える必要があり、high設定のワールドでGPUメモリ約2.5 GB、RAM約1.4 GB、1080pでレンダーターゲット約300 MBを要するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone https://github.com/BerkZerker/Lithium-Voxel-Engine`、`cd Lithium-Voxel-Engine`の後、Linux/macOSでは`./start.sh`、Windowsでは`start.bat`または`./start.ps1`を実行。初回ビルドには時間がかかると説明されている。

## 変更履歴

- 2026-12-28: 初回登録
