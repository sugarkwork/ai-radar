---
name: "Foster"
genre: "other"
url: "https://github.com/FosterFramework/Foster"
repo: "FosterFramework/Foster"
license: "MIT"
stars: 904
language: "C#"
created: "2023-08-19"
updated: "2026-12-15"
forks: 73
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 34
size_kb: 113763
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発途上で、頻繁な破壊的変更の可能性があると説明している。独立した実行検証は未実施。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125892323141623890"]
fetched_at: "2026-12-30T19:39:08.536894+00:00"
---

# Foster

## 出来ること

- C#でクロスプラットフォームの2Dゲームを構築するためのフレームワーク。SDL_GPUで描画し、2D描画用の組み込みシェーダーを備える。アプリケーション実行時に使用するグラフィックスデバイスを選択できる。独自シェーダーを使う場合は、対象Rendererに対応する形式のシェーダーを用意する必要がある。

## 目的・背景

- 小規模で2Dに重点を置いたゲームフレームワーク。READMEは他のフレームワークやAPI、特にFNAから影響を受けたと記載している。

## 依存関係

- README記載の要件は.NET 10.0、C# 14、SDL3。SDL3にはGitHub Actions経由で各種プラットフォーム向けのビルド済みバイナリがあると説明されている。

## 実行条件

- NuGetのFosterFrameworkパッケージを参照するか、リポジトリを取得してFoster/Framework/Foster.Framework.csprojを参照する。対応OSの具体的な一覧はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. .NET 10.0とC# 14の環境を用意する。2. NuGetのFosterFrameworkパッケージを追加するか、ソースを取得してFoster/Framework/Foster.Framework.csprojへの参照を追加する。3. 導入例はSamplesリポジトリのデモを参照する。

## 変更履歴

- 2026-12-30: 初回登録
