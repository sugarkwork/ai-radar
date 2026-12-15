---
name: "TreeGen Studio"
genre: "3d-motion"
url: "https://github.com/SamG-Coder/ProcThreeTree"
repo: "SamG-Coder/ProcThreeTree"
license: "MIT"
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-15"
forks: 103
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 143831
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はv2.9.0および1,441 assets、1,362 plant presetsと述べるが、添付READMEはv2.15.0および1,365 plant presetsを示す。READMEでは投稿のv2.9.0と1,441 assetsを確認できない。 投稿ではv2.9.0と1,441 assets、1,362 plant presetsと述べていますが、添付READMEはv2.15.0を示し、1,365 plant presetsと記載しています。投稿の数値はREADMEで確認できません。READMEにある機能・手順も独立実測ではなく、実用性や再現性は未確認です。"
stars: 651
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SamGCoder/status/2132325565394997337"]
fetched_at: "2026-12-15T08:48:27.689885+00:00"
---

# TreeGen Studio

## 出来ること

- READMEによると、TreeGen StudioはWebGL2対応ブラウザー内で樹木のジオメトリとテクスチャをローカル生成します。樹木の形状・シェーダーグラフを編集し、LOD、風データ、各種モデル形式を出力できます。README記載の対応先はUnity、Unreal Engine、Godot、Blender、Three.jsです。

## 目的・背景

- READMEは、植物プリセットや景観アセットを使った樹木モデル作成と、複数のゲームエンジン・制作ソフトへの取り込みを案内しています。投稿者は国別コレクションの拡充、種ごとの参照写真との比較、枝・樹皮・葉・成長パターンの改善を述べていますが、これらは投稿者の説明です。

## 依存関係

- READMEには、Studioの生成処理がWebGL2対応ブラウザー内でローカルに動作するとあります。エンジンプラグイン導入には各対象ソフトウェアが必要です。バージョン要件やその他の依存関係は、添付READMEの範囲では不明です。

## 実行条件

- README記載のオフライン利用手順は、TreeGen.zipを展開し、TreeGen.htmlを開く方法です。Studioの生成にはWebGL2対応ブラウザーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのチュートリアルでは、English Oakの例を開き、Shape → Trunk → Heightを調整して保存します。LODsでGame、3 levels、Collision → Trunk + limbsを選び、Export → Engine pluginsから.treegenを保存できます。取り込みは、Engine kitを展開し、UnityではPackage Managerからplugins/unity/package.jsonをディスクよりインストール、Unreal Engineではplugins/unreal/TreeGenをプロジェクトのPluginsにコピーしてC++ Editor targetを再ビルド、Godotではaddons/treegenをres://addons/treegenにコピーして有効化、Blenderではplugins/blender/treegen.pyをアドオンとしてインストールする手順が記載されています。

## 変更履歴

- 2026-12-15: 初回登録
