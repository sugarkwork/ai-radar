---
name: "TrajectoryCrafter"
genre: "video-gen"
url: "https://github.com/TrajectoryCrafter/TrajectoryCrafter"
flags: ["unverified"]
risk_notes: "ライセンス・利用制限と対応OSは添付READMEでは確認できない。unverified。実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "TrajectoryCrafter/TrajectoryCrafter"
stars: 903
forks: 47
open_issues: 30
size_kb: 40709
language: "Python"
created: "2025-02-17"
updated: "2025-12-17"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:53:35.939419+00:00"
---

# TrajectoryCrafter

## 出来ること

- 作者によれば、単眼動画から新しい視点の映像を生成し、カメラの姿勢を精密に制御できる。物体と動きが明瞭な動画を得意とし、複雑な場面では基盤となる動画拡散モデルの生成能力に制約される。

## 目的・背景

- 動画拡散モデルを利用して、撮影済みの単眼動画のカメラ軌道を変更する研究プロジェクト。論文はICCV 2025の引用情報とともにREADMEから参照できる。

## 依存関係

- Conda、Python 3.10、requirements.txt記載のパッケージ、学習済みモデルを使用する。モデルはHugging Faceから読み込むか、Hugging FaceまたはGit LFS経由で取得する手順が示されている。

## 実行条件

- 作者はVRAM 28GB以上のGPUを推奨。対応OSの明記はない。ローカルにモデルを配置する場合はinference.pyの既定パスを変更する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は以下。
```bash
git clone --recursive https://github.com/TrajectoryCrafter/TrajectoryCrafter.git
cd TrajectoryCrafter
conda create -n trajcrafter python=3.10
conda activate trajcrafter
pip install -r requirements.txt
```
必要に応じて `sh download/download_hf.sh` または `sh download/download_lfs.sh` でモデルを取得し、inference.pyのモデルパスを変更する。docs/config_help.mdを参照して推論設定とカメラ軌道を指定する。CLIは `sh run.sh`、ローカルGradioデモは `python gradio_app.py`。

## 変更履歴

- 2026-12-23: 初回登録
