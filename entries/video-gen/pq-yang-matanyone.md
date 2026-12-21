---
name: "MatAnyone"
genre: "video-gen"
url: "https://github.com/pq-yang/MatAnyone"
repo: "pq-yang/MatAnyone"
stars: 1658
forks: 116
open_issues: 32
size_kb: 69990
language: "Python"
created: "2025-02-02"
updated: "2026-03-04"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Y0urDumble/status/2134733995405377559"]
fetched_at: "2026-12-21T06:16:17.689179+00:00"
---

# MatAnyone

## 出来ること

- 人物を指定して動画から前景とアルファ動画を抽出する。複数人物は初期マスクを切り替えて個別に処理できる。境界の細部と人物領域の安定性は作者が説明する機能。

## 目的・背景

- 動画内の人物を背景から分離するためのフレームワーク。作者は一貫したメモリ伝播による動画マッティングを提案している。独立した品質評価は未実施。

## 依存関係

- READMEではConda、Python 3.8、pipによるインストールを案内している。ローカルのGradioデモにはFFmpegが必要。学習済みモデルはv1.0.0の配布先から取得でき、初回推論時の自動取得にも対応すると記載されている。

## 実行条件

- 推論には動画またはフレーム画像と、対象人物の初期フレーム分割マスクを使用する。READMEではmp4、mov、aviの例を示している。OS、GPU要件、利用許諾条件は添付READMEから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/pq-yang/MatAnyone` を実行し、`cd MatAnyone` で移動する。
2. `conda create -n matanyone python=3.8 -y`、`conda activate matanyone`、`pip install -e .` を実行する。
3. 必要に応じて `pretrained_models/matanyone.pth` にモデルを配置する。
4. 動画とマスクを用意し、`python inference_matanyone.py -i inputs/video/test-sample1.mp4 -m inputs/mask/test-sample1.png` を実行する。
5. READMEによれば結果は `results` に保存される。

## 変更履歴

- 2026-12-21: 初回登録
