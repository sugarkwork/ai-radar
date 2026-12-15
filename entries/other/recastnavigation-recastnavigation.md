---
name: "Recast Navigation"
genre: "other"
url: "https://github.com/recastnavigation/recastnavigation"
repo: "recastnavigation/recastnavigation"
license: "Zlib"
stars: 8741
language: "C++"
created: "2013-09-15"
updated: "2026-02-27"
forks: 1927
open_issues: 139
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 28903
archived: false
flags: ["unverified"]
risk_notes: "投稿の「壁で詰まる問題を完全に解消」や大作級の品質・効果はREADMEで確認できず、保証されません。Zlibライセンスは確認しましたが、商用利用の具体的な条件は添付READMEの記載だけでは確認していません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/JakerJoe1/status/2132336033291530468"]
fetched_at: "2026-12-15T10:37:30.763567+00:00"
---

# Recast Navigation

## 出来ること

- 公式READMEによると、Recastはレベル形状からナビメッシュを生成し、Detourはナビメッシュの実行時読み込み、経路探索、クエリを担います。DetourCrowdにはエージェント移動、衝突回避、群衆シミュレーションがあります。大規模レベル向けのナビメッシュストリーミングはDetourTileCacheが担当します。これらはライブラリの機能説明であり、投稿にある「壁で詰まる問題を完全に解消」する保証を示すものではありません。

## 目的・背景

- ゲームのレベル形状からナビメッシュを作成し、ゲーム内のナビゲーションに利用するC++ライブラリです。READMEは、単一ナビメッシュは比較的単純で静的なケース向け、タイル型は大規模で動的な環境に適し、再ベイクや階層的経路計画、データストリーミングを可能にすると説明しています。

## 依存関係

- READMEでは、RecastとDetourのビルドに必要なのはC++98準拠のコンパイラのみと説明されています。

## 実行条件

- READMEの説明ではC++98準拠コンパイラでビルドできます。OS別の条件は添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはビルドとプロジェクトへの統合についてDocs/_2_BuildingAndIntegrating.mdを参照するよう案内しています。ナビメッシュ生成の例としてRecastDemo/Source/Sample_SoloMesh.cpp、Detourでの経路生成の例としてRecastDemo/Source/NavMeshTesterTool.cppを挙げています。手順の詳細はこれらの資料を参照してください。

## 変更履歴

- 2026-12-15: 初回登録
