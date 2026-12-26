---
name: "AnimalLift"
genre: "other"
url: "https://github.com/Chuny1/AnimalLift"
repo: "Chuny1/AnimalLift"
license: "unknown"
stars: 49
language: "Python"
created: "2026-09-08"
updated: "2026-09-08"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16244
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載内容を掲載。独立した動作確認は未実施。リポジトリのライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/thegreatest_sv/status/2123839541379518841"]
fetched_at: "2026-12-26T05:16:07.127530+00:00"
---

# AnimalLift

## 出来ること

- READMEでは、入力画像から動物の形状・外観・ヘアを予測し、メッシュ、UVテクスチャ、ヘアデータを出力すると説明。出力をBlenderで読み込み、.blendシーンとして保存する手順も掲載されています。

## 目的・背景

- 単一画像から動物メッシュ、UVテクスチャ、ヘアを生成するプロジェクトとしてREADMEに記載。推論はPythonで実行し、結果をBlenderで利用する構成です。

## 依存関係

- README記載の推論環境はPython 3.10.20、PyTorch 2.4.0 + CUDA 12.4、torchvision 0.19.0 + CUDA 12.4。推論用チェックポイントと補助アセットが必要で、初回のモデル読み込み時にSD VAEとDINOv2の重みをダウンロードする場合があります。Blender出力にはBlender 4.2とEssentials procedural hair assetsを使用するとしています。

## 実行条件

- READMEのテスト環境はLinux x86_64、NVIDIA GPU、CUDA 12.4対応ドライバー、Python 3.10.20、Blender 4.2。推論はPython環境で実行し、Blender読み込み・.blend出力はBlender付属Python環境を使う手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Python 3.10.20の環境を作成してrequirements.txtを導入し、AnimalLiftチェックポイントをckpt/へ配置、補助アセットをassets/に用意した後、`python test.py --max_images 1 --batch_size 1`を実行。続けて`blender --background --python-exit-code 1 --python load_blender.py -- --results_dir outputs/test`を実行すると、`outputs/test/blender/<sample>.blend`へ保存する流れです。

## 変更履歴

- 2026-12-26: 初回登録
