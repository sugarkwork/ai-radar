---
name: "BlenderAlchemy"
genre: "3d-motion"
url: "https://github.com/ianhuang0630/BlenderAlchemyOfficial"
flags: ["unverified"]
risk_notes: "添付READMEでは環境構築手順の詳細とライセンスを確認できない。効果は著者の報告に基づき、実用・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "ianhuang0630/BlenderAlchemyOfficial"
stars: 99
forks: 3
open_issues: 1
size_kb: 29319
language: "Python"
created: "2024-04-30"
updated: "2024-12-06"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134015593837916512"]
fetched_at: "2026-12-23T09:24:54.566835+00:00"
---

# BlenderAlchemy

## 出来ること

- 視覚言語モデルを使い、Blenderの編集用Pythonスクリプトの候補を生成し、レンダリング結果を評価する。READMEには手続き型マテリアル、形状キー、照明の編集例がある。生成した候補と採用された編集のコード・画像のパスも取得できる。

## 目的・背景

- 作者は、ノード接続などの反復的な編集を、視覚に基づく編集生成器と状態評価器の探索で支援する方式を提案している。テキストや参照画像を目標に使用し、画像生成モデルの参照画像で抽象的な指示を具体化する。

## 依存関係

- READMEの実行例はPython、Blender、設定したモデルのAPIキーを使用する。GPT4V、Gemini、Claudeなどを設定例に挙げている。使用するモデルの認証情報ファイルのパスを指定する。

## 実行条件

- 開始用.blend、レンダリング用スクリプト、編集対象スクリプト、YAML設定が必要。設定でBlenderの実行パス、モデル、プロンプト、探索設定、出力先を指定する。READMEの顔編集例ではblender_commandにInfinigenのBlenderバイナリを指定する。バージョン要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの環境構築手順に従い、使用モデルのAPIキーを保存する。
2. configs/wood_to_marble.yamlのプロンプト、認証情報のパス、Blenderの実行パス、出力先を確認する。
3. リポジトリのルートで次を実行する。
```bash
python main.py --starter_blend starter_blends/BSDF_experiments.blend --blender_base blender_base/infinigen_render_materials.py --blender_script blender_scripts/material_examples/infinigen_wood_example.py --config configs/wood_to_marble.yaml
```
4. 出力先のbest_of.png、init_render.png、renders/、scripts/、thought_process/を確認する。

## 変更履歴

- 2026-12-23: 初回登録
