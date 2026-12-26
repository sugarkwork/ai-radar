---
name: "Neural Jacobian Fields"
genre: "3d-motion"
url: "https://github.com/ThibaultGROUEIX/NeuralJacobianFields"
repo: "ThibaultGROUEIX/NeuralJacobianFields"
license: "unknown"
stars: 161
language: "Python"
created: "2022-09-30"
updated: "2025-04-24"
forks: 12
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33341
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス記載がなく、利用条件は不明。投稿にある人間学習モデルからバニーへの適用例は、添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136582772055527604"]
fetched_at: "2026-12-26T08:16:14.343167+00:00"
---

# Neural Jacobian Fields

## 出来ること

- READMEによると、Neural Jacobian Fields（NJF）はメッシュを別のメッシュへ変形するニューラルネットワーク構成で、三角形分割に依存しない変形を目指す。学習用途としてパラメータ化、登録、モーフィング、ARAP変形を挙げている。推論用の事前学習済み重みとデモスクリプトが提供される。

## 目的・背景

- SIGGRAPH 2022論文「Neural Jacobian Fields: Learning Intrinsic Mappings of Arbitrary Meshes」の実装。READMEは、形状間の変形を学習し、異なる三角形分割のメッシュにも適用できる一般的な手法として説明している。

## 依存関係

- README記載のインストール手順ではPython 3.9のconda環境を作成し、PyTorchとtorchvision（CUDA 11.3用wheelを指定）、libigl、trimesh、pytorch_lightning、matplotlib、easydict、cholespy、fire、torch-scatter、torch-sparseを導入する。Polyscopeは推論デモ用にpipで導入する。macOSではtorch-scatterとtorch-sparseにCPU用wheelの例が示されている。

## 実行条件

- 推論デモは`python demo_scripts/demo_morph_any_shape_into_any_other.py -with_WKS 0 -source_mesh ./data/source.obj -target_mesh ./data/target.obj`で実行する。学習例は`python training_scripts/script_train_default.py`。独自データではメッシュを置いたフォルダに`data.json`を用意し、source/targetのペアを記載する。各ペアのsourceとtargetは密な対応関係にある必要がある。STARの人体メッシュをオンザフライ生成する機能には、STARの別途インストールが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推論例に従い、依存関係をインストールしてsourceとtargetのメッシュを指定し、デモスクリプトを実行する。学習では学習用メッシュ群とsource/targetペアを列挙した`data.json`を準備して学習スクリプトを実行する。実環境での動作や再現性は未確認。

## 変更履歴

- 2026-12-26: 初回登録
