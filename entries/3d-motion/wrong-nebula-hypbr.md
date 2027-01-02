---
name: "hypbr"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/hypbr"
repo: "wrong-nebula/hypbr"
license: "MIT"
language: "Python"
updated: "2026-11-25"
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できた範囲では、生成・配布される素材自体のライセンス、商用利用条件、帰属表示、形式ごとの対応条件は不明です。README末尾は途中で切れており、後続の書き出し手順も確認できていません。"
stars: 155
forks: 13
open_issues: 0
size_kb: 244067
created: "2026-11-21"
commits_30d: 0
commits_90d: 51
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2129901241073385846"]
fetched_at: "2027-01-02T10:38:19.808224+00:00"
---

# hypbr

## 出来ること

- READMEによると、hypbrはシームレスにタイル可能な15マップのPBR素材セットを任意解像度で生成し、素材検索、天候・風化表現、2素材のブレンド、プレビューを提供します。素材のspec cardには、推奨用途、実寸タイルサイズ、投影方式、シェーダー設定、素材の組み合わせなどが含まれ、Blender bpy用スニペットも掲載されます。READMEには、Unity・Godot・Unreal・Blender等への書き出し例もありますが、添付文面がその手順の途中で切れているため、詳細は確認できていません。

## 目的・背景

- READMEは、AIエージェントが素材を選び利用できる500種のPBR素材アトラスと、周期的な手続き型PBR生成器としてhypbrを紹介しています。400素材についてPoly HavenおよびambientCGのCC0スキャン449点を参照した較正を行う、とプロジェクトが説明しています。これはREADME上の説明であり、独立した再現・品質評価は確認していません。

## 依存関係

- READMEでは、基本構成はNumPyとPillowで、素材生成・ブレンド・風化・書き出し・検証はNumPyのみで実行できると説明されています。GPU向けのPyTorchは任意で、neural機能にはtorch、transformers、ONNX Runtimeが必要と記載されています。

## 実行条件

- READMEにはPython環境でのインストール例（git clone後に pip install -e .）があります。PyTorch利用時はHYPBR_DEVICEでcpu・mps・cudaを選べるとの記載があります。README掲載のCPU性能値はApple Silicon、HYPBR_DEVICE=cpu、4スレッドでのプロジェクト報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてディレクトリへ移動し、pip install -e .でインストールします。素材一覧は hypbr list、素材生成は hypbr synth patinated_verdigris_bronze --size 1024 --out ./output/pbr の形式で実行します。

## 変更履歴

- 2027-01-02: 初回登録
