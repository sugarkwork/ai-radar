---
name: "Nebula engine"
genre: "other"
url: "https://github.com/gscept/nebula"
repo: "gscept/nebula"
license: "unknown"
stars: 1119
language: "C++"
created: "2019-01-09"
updated: "2026-12-23"
forks: 67
open_issues: 30
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 236233
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinuxをWIPとし、GPU/ドライバーにVulkan 1.2以上、C++20対応コンパイラー、CMake 3.21以上、Python 3を要求している。リポジトリのライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123687800033669336"]
fetched_at: "2026-12-25T12:03:22.752880+00:00"
---

# Nebula engine

## 出来ること

- データ駆動型のゲームエンジンとして、ECS、マルチスレッド、C# scripting、レンダリングフレームワークとシェーダーを提供するとREADMEに記載。レンダリング機能にはPBR、ボリュメトリックフォグ、スキニングとアニメーション、バーチャルテクスチャリング、Vulkanなどが含まれる。テストベンチ、ベンチマーク、プロファイリングツールも列挙されている。

## 目的・背景

- エンティティ管理はデータベース中心の設計を維持しながらECSを採用する方針とREADMEに記載。データ指向・データ駆動設計、自動シリアライズ/デシリアライズを特徴として挙げている。

## 依存関係

- READMEの要件はC++20対応コンパイラー、Vulkan 1.2以上に対応するGPUとドライバー、CMake 3.21以上、Python 3。依存リポジトリの取得にはFipsを使い、通常セットアップでは `fips fetch`、依存ビルドでは `fips physx build vc17 debug` と `fips gpulang setup` を案内している。

## 実行条件

- README記載の対応OSはWindowsとLinux（LinuxはWIP）。GPUとドライバーはVulkan 1.2以上が必要。Visual Studio構成の例として `win64-vstudio-debug` を示し、Visual Studio 2022ではPhysXビルド時に `vc16` または `vc15` を使う案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは最速のセットアップとしてNebula-demoを取得する方法を案内している。demoリポジトリの `setup.bat` で依存関係のセットアップとソリューションの構成を行い、`fips open` で起動する。手動の場合は `fips build`、`fips run assetbatcher`、`fips run nebula-demo --` を実行し、エディターUIを有効にするには `-editor` を付ける。

## 変更履歴

- 2026-12-25: 初回登録
