---
name: "NeuralSketch2Surf"
genre: "3d-motion"
url: "https://github.com/Hongsheng-Y/NeuralSketch2Surf"
repo: "Hongsheng-Y/NeuralSketch2Surf"
license: "unknown"
stars: 26
language: "Python"
created: "2026-04-27"
updated: "2026-07-20"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 50278
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・品質は論文または作者の報告で、独立実測ではありません。薄い隙間や小さく離れた形状はボクセル解像度の制約を受け、開いた面や単独の装飾ストロークは対象外とされています。モデル重みは別途配布され、リポジトリのライセンスは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137715227277898167"]
fetched_at: "2026-12-29T03:41:36.262790+00:00"
---

# NeuralSketch2Surf

## 出来ること

- 疎で向きのない3Dスケッチから閉じたサーフェスを再構成する。公式READMEによると、入力スケッチをボクセル化し、S2V-Netで占有場を予測、Marching Cubesでメッシュ化した後、忠実度と平滑さを調整できる。推論スクリプトはOBJを読み、再構成OBJと確率格子などを含むNPZを出力する。Polyscopeの平滑化ツールには修復・OBJ出力機能がある。開いた面と孤立した装飾ストロークはREADMEで現行対象外とされる。

## 目的・背景

- 手描きやVRの疎な3D曲線から形状を復元する研究実装。READMEでは、法線、筆画順序、リボン形状、ユーザー作成の粗いプロキシ形状を必要としない方式として説明されている。占有予測は112³格子上で行う。速度や比較評価はREADMEが論文の報告として紹介する内容で、独立に確認された実測値ではない。

## 依存関係

- Python 3.9環境、requirements.txt記載のパッケージ、適合するPyTorchビルドを使用する。READMEは一部の形状ユーティリティでiglをimportするとし、環境にない場合はPython libiglの導入を案内している。

## 実行条件

- READMEの例はconda環境を作成して依存パッケージを導入し、別途取得したTorchScript .ptまたはPyTorch Lightning .ckptをcheckpoints/best_model_jit.ptに置いて実行する。入力は頂点と線要素を含むOBJで、OBJ面も受け付けエッジを曲線に変換する。READMEにはCUDA/CPU推論スクリプトとあるが、具体的な対応OSや最低ハードウェア要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順に従いPython 3.9のconda環境を作成し、requirements.txtをインストールする。必要な環境ではlibiglも導入する。
2. Hugging Faceの配布先からチェックポイントを取得し、checkpoints/best_model_jit.ptに配置する。
3. `python inference.py --model_path checkpoints/best_model_jit.pt --input_dir data/sketch_dataset_112/geo --output_dir results --threshold 0.6 --img_size 112 --margin 1.2` を実行する。
4. 必要なら `python smooth.py path/to/sketch.obj path/to/reconstruction_mesh.obj` を実行し、Polyscope上で忠実度と平滑さを調整して修復・OBJ出力する。

## 変更履歴

- 2026-12-29: 初回登録
