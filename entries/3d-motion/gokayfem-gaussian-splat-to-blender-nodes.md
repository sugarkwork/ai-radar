---
name: "Gaussian splat to Blender nodes"
genre: "3d-motion"
url: "https://github.com/gokayfem/gaussian-splat-to-blender-nodes"
repo: "gokayfem/gaussian-splat-to-blender-nodes"
stars: 95
forks: 3
open_issues: 0
size_kb: 734
language: "Python"
created: "2026-10-24"
updated: "2026-10-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132566042283258350"]
fetched_at: "2026-12-26T13:50:45.833034+00:00"
---

# Gaussian splat to Blender nodes

## 出来ること

- Gaussian splatを観測資料として、意味のある形状・パラメータ・マテリアルを持つ編集可能なBlenderシーンへ再構成するエージェント向けワークフロー。Geometry NodesとShader Nodesによる構築、共通カメラからのレンダリング比較、シーン構造監査、任意のキャプチャ外観マッピングを含む。READMEは、構造監査が特定の構造チェックを示すもので、見た目の類似性を証明するものではないと説明している。

## 目的・背景

- ワンクリック変換器ではなく、参照スプラットから測定座標系・カメラを整え、シーンを部品ごとに構築・確認するためのツールキット。Garden例では複数の部品をノードで生成する。READMEによると、Gardenの元スキャンとフィット済みハイブリッド素材はリポジトリに同梱されない。

## 依存関係

- 外観マッピングの投影処理にはNumPy、SciPy、Pillowが必要とREADMEに記載。Blender内のUV準備・可視性マップ作成と結果のパッキング、および通常のPythonによる画像投影を組み合わせる。

## 実行条件

- README記載の条件はPython 3.10以上、Blender 5.0以上。ローカル統合確認にはBlender 5.0.1を使用したと作者が記載し、他バージョンは利用前の確認を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキャンなしで試す場合は、README記載のstarter.pyで.blendを生成し、audit_blend.pyで監査し、cameras.pyでカメラマニフェストを作成してrender_manifest.pyでレンダリングする。再構成は、入力資料・視点・品質目標を指定し、座標系とカメラの整合、主要部品の構築、詳細修正、比較記録の順に進める案内がある。外観マッピングはprepare → project → assembleの3コマンド。

## 変更履歴

- 2026-12-26: 初回登録
