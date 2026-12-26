---
name: "NVIDIA RTXGI SDK"
genre: "other"
url: "https://github.com/NVIDIA-RTX/RTXGI"
repo: "NVIDIA-RTX/RTXGI"
flags: ["unverified"]
risk_notes: "READMEはSDKライセンスをLicense.mdへ案内しているが、ライセンス本文は添付されていないため、利用条件は未確認。投稿が述べるray-coneヒューリスティックの具体的な手順も、添付READMEには記載がない。 GitHub APIでライセンスを確認できていません。"
stars: 383
forks: 41
open_issues: 0
size_kb: 46572
language: "C++"
created: "2024-03-13"
updated: "2026-11-12"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136748854028472662"]
fetched_at: "2026-12-26T21:02:54.010665+00:00"
---

# NVIDIA RTXGI SDK

## 出来ること

- READMEによると、パストレーシング中にジオメトリへ当たった際の出射放射輝度をサンプリングするワールド空間放射輝度キャッシュ技術として、AIベースで実験的なNeural Radiance Cache（NRC）とSpatially Hashed Radiance Cache（SHaRC）を扱う。DX12およびVulkanの統合例、両技術のドキュメントとサンプルを含む。

## 目的・背景

- 間接照明をリアルタイムで扱うための放射輝度キャッシュ技術を示すSDK。READMEは、一次レイを通常のパストレーシングで処理し、間接バウンス評価にキャッシュを使う構成や、キャッシュ参照で経路追跡のコストを抑える構成を説明している。性能・画質に関する説明はREADMEの記述であり、独立実測ではない。

## 依存関係

- README記載の前提は、SHaRCではDXR対応GPU、NRCではTuring世代以降のNVIDIA GPU（arch 70以上）、CMake v4.5.0、Git LFS、Vulkan SDK 1.4.363.1、Visual Studio 2022、Windows SDK 10.0.20348.0以上。SHaRCはベンダー固有要件なしでより広いハードウェアをサポートするとREADMEにある。

## 実行条件

- READMEはDX12およびVulkanのサンプル統合を案内し、ビルドと実行の手順はQuick Start guideを参照するよう記載。添付READMEだけでは、各サンプルの詳細な実行手順や追加条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからQuick Start guideを開き、サンプルのビルド・実行手順を確認する。NRCまたはSHaRCを統合する場合は、それぞれのintegration guideを参照する。添付READMEにはray-coneヒューリスティックの詳細手順は含まれない。

## 変更履歴

- 2026-12-26: 初回登録
