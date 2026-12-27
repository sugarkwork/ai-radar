---
name: "NVIDIA Isaac Sim"
genre: "other"
url: "https://github.com/isaac-sim/IsaacSim"
repo: "isaac-sim/IsaacSim"
flags: ["unverified"]
risk_notes: "READMEにはApache-2.0のバッジがありますが、提示資料にはLICENSE本文がなく、ソースコードや各コンポーネントの利用条件を確定できません。ビルド時にはNVIDIAの複数の規約とIsaac Sim Asset Licenseへの同意が必要とREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
stars: 4693
forks: 619
open_issues: 94
size_kb: 73412
language: "Python"
created: "2025-05-28"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131972591145341361"]
fetched_at: "2026-12-27T07:25:14.546778+00:00"
---

# NVIDIA Isaac Sim

## 出来ること

- ロボットや環境のシミュレーション、ロボットのインポート・エクスポート、センサーのシミュレーション、合成データ生成、ROS連携などに使うシミュレーション基盤。READMEはURDF、MJCF、CAD形式からのロボットシステムのインポートにも言及しています。

## 目的・背景

- READMEでは、現実的な仮想環境でAIロボットを開発・テスト・訓練・展開するための、NVIDIA Omniverse上のシミュレーションプラットフォームと説明されています。機能や効果の記述はREADMEによる説明で、独立した性能評価ではありません。

## 依存関係

- READMEに記載されたビルド要件にはGit、Git LFSが含まれます。Linuxではbuild-essentialとGCC/G++ 11が必要とされ、WindowsのC++開発にはVisual Studio 2022、Windows SDK、MSVCが記載されています。ビルド時にOmniverse Kit SDK、拡張機能、ツールを取得するためのインターネット接続も必要です。

## 実行条件

- README記載の対象OSはWindows 11とLinux（Ubuntu 24.04/26.04）。GPU要件としてローカルワークステーション向けの最低構成にRTX 4080、データセンター向けにA40が挙げられています。初回ビルド時にはNVIDIA Software License Agreement、Product-Specific Terms for NVIDIA AI Products、NVIDIA Isaac Sim Asset Licenseへの同意が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startは、リポジトリをcloneし、`git lfs install`と`git lfs pull`を実行してから、Linuxでは`./build.sh`、Windowsでは`build.bat`を実行する手順です。ビルド後はプラットフォーム別の`_build`配下に移動して`isaac-sim.sh`または`isaac-sim.bat`を起動します。

## 変更履歴

- 2026-12-27: 初回登録
