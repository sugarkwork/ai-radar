---
name: "CytoNucs"
genre: "other"
url: "https://github.com/podtyazhki1337/Cyto-Nucs-Stardist-2D-3D"
repo: "podtyazhki1337/Cyto-Nucs-Stardist-2D-3D"
stars: 10
forks: 1
open_issues: 0
size_kb: 19733
language: "Python"
created: "2025-10-20"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 58
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134829398411084138"]
fetched_at: "2026-12-21T10:47:19.277761+00:00"
---

# CytoNucs

## 出来ること

- 細胞と核、腎臓と腫瘍など、入れ子構造の物体を2D画像・3Dボリュームで分割する。READMEによれば、各物体のマスクと子から親への対応を出力する。

## 目的・背景

- StarDistによる物体候補の検出に、候補をプロンプトとするマスク精緻化を組み合わせる。複数階層の対応付けと部分的なアノテーションを扱う設計。性能比較は著者の論文に基づく。

## 依存関係

- Python 3.10、TensorFlow 2.18（Keras 3）、StarDist 0.9.1、CSBDeep 0.8.1、NumPy 1.26。Docker利用時はNVIDIA Container Toolkitを使用。

## 実行条件

- READMEのDockerクイックスタートはLinux、NVIDIA GPU、Docker、NVIDIA Container Toolkitを前提とする。Python環境ではCPU推論も可能と記載。入力画像には選択したモデルが学習したチャネルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。実用性・再現性は未確認（unverified）。
```bash
git clone https://github.com/podtyazhki1337/Cyto-Nucs-Stardist-2D-3D.git
cd Cyto-Nucs-Stardist-2D-3D
docker/run.sh segment helacytonuc_e7_clean my_images my_labels
```
初回はコンテナとモデルを取得する。出力先は核・細胞のラベル画像と親子対応JSON。

## 変更履歴

- 2026-12-22: 初回登録
