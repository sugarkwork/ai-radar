---
name: "SmartCore"
genre: "3d-motion"
url: "https://github.com/SamG-Coder/SmartCore"
repo: "SamG-Coder/SmartCore"
license: "MIT"
flags: ["unverified"]
risk_notes: "約120 fpsという性能値はREADME内の作者報告で、独立した実測として確認したものではありません。"
stars: 59
forks: 6
open_issues: 0
size_kb: 43406
language: "C#"
created: "2026-12-06"
updated: "2026-12-08"
archived: false
commits_30d: 35
commits_90d: 35
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130781533657350402"]
fetched_at: "2026-12-28T07:49:05.988594+00:00"
---

# SmartCore

## 出来ること

- 草地、道路、雲、建物、地面、地形などを手続き生成して描画するC#アプリ。READMEによると、草はGPU上で生成し、雲の移動と草の揺れは同じ風に連動する。保存済みメッシュやペイント済みテクスチャを使わない構成と説明されている。

## 目的・背景

- 空・草地・道路などを同じ光源条件の屋外シーンとして描画するプロジェクト。READMEでは、空・草地・道路を実物の写真と比較して調整したと作者が説明している。

## 依存関係

- .NET 11 SDK、Vulkan SDK（ビルド時のシェーダーコンパイルにglslcを使用）、Native AOT公開用のVisual Studio C++ build toolsが必要。GPUとVulkan 1.3対応ドライバーが必要で、ハードウェアレイトレーシングは雲のパストレーサー用の任意要件。

## 実行条件

- README記載の開発・テスト環境はWindows 11、NVIDIA RTX 5080。Vulkan 1.3のdynamic renderingとsynchronization2が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellで `dotnet run --project src/SmartCore` を実行するとDebug/JITで起動する。Native AOT版は `dotnet publish src/SmartCore -c Release` で公開する。例として `SmartCore --weather broken --lawn patchy` で雲の影がかかる草地を表示できる。

## 変更履歴

- 2026-12-28: 初回登録
