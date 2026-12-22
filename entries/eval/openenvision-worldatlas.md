---
name: "WorldAtlas"
genre: "eval"
url: "https://github.com/OpenEnvision/WorldAtlas"
repo: "OpenEnvision/WorldAtlas"
license: "MIT"
stars: 181
language: "Python"
created: "2026-03-28"
updated: "2026-12-08"
forks: 1
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 17
size_kb: 922115
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、公式検証用の65% private splitとJEDi/FVMD用の参照動画コーパスは主催者が保持している。公開splitだけで公式結果を再現できるとは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Wanhua_Ethan_Li/status/2134105978044063909"]
fetched_at: "2026-12-22T16:20:49.691786+00:00"
---

# WorldAtlas

## 出来ること

- READMEでは、動画・3D・4D・インタラクティブなworld generation systemを共通の評価枠組みで評価するベンチマークと説明されている。画像条件付き生成（image_static、image_dynamic）と、30秒・60秒のclosed-loop memory trackを扱い、世界の描画、視点や時間をまたぐ状態維持、物理的に妥当な変化、介入に応じた変更などを評価する。これらはREADMEに記載されたベンチマークの目的・評価項目であり、各システムの実性能を独立に確認した結果ではない。

## 目的・背景

- 異なるworld generation方式を、共通のタスク意味と能力枠組みで比較し、視覚的な忠実度だけでは一貫したworld stateや制御可能性を示せない点を診断することを目的としている。READMEは10,000件の画像・動画評価例を収録すると説明している。

## 依存関係

- README記載の主な前提はLinux、NVIDIA GPU、Python 3.10以上、ffmpeg/ffprobe、git、git-lfs、wget、unzip、CUDA Toolkit（nvccとC++ compiler。コンパイルが必要なmetric extension用）。評価環境はnumpy<2を前提とし、JAX系metric、MegaSAM、ViPE、各生成モデルadapterは別のPython環境に分けることが推奨されている。

## 実行条件

- READMEのQuick StartではPyTorch CUDA 12.1 wheelの導入後に `pip install -r requirements/eval-gpu.txt -e .` を実行する。データセットは約73 GBで、Hugging Faceから取得する場合はdataset termsへの同意と `huggingface-cli login` が必要と記載されている。評価用チェックポイント取得にはsuite別または全suite向けのスクリプトが用意されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のLinux/NVIDIA GPU等の前提を用意し、CUDA 12.1に合うPyTorch wheelと `requirements/eval-gpu.txt` を導入する。2. Hugging FaceまたはModelScopeからデータセットを `data/` に取得する。3. `worldatlas build-manifest --config config/benchmark.yaml` でmanifestを作る。4. `python scripts/checkout_dependencies.py --metrics` でmetric repositoryを取得し、`bash scripts/download_metric_checkpoints.sh --suite image_static` などでチェックポイントを取得する。READMEにはreference corpusのindex作成として `worldatlas build-reference-corpus --config config/benchmark.yaml` も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
