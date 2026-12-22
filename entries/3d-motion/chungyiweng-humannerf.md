---
name: "HumanNeRF"
genre: "3d-motion"
url: "https://github.com/chungyiweng/humannerf"
repo: "chungyiweng/humannerf"
stars: 816
forks: 86
open_issues: 43
size_kb: 52
language: "Python"
created: "2022-06-08"
updated: "2023-09-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134544331138609568"]
fetched_at: "2026-12-21T07:38:21.190056+00:00"
---

# HumanNeRF

## 出来ること

- 単眼動画の人物を学習し、指定フレームの自由視点画像、観測された動作、Tポーズの外観をレンダリングできると公式READMEは説明している。

## 目的・背景

- CVPR 2022のHumanNeRF公式実装。人物の映像を用いて、元のカメラ位置以外からの見え方を生成する研究向けコード。

## 依存関係

- PyTorch、Python 3.7、Conda、requirements.txtのパッケージ、別途取得する性別中立のSMPLモデルが必要。独自動画には人物マスク、SMPL姿勢・形状、カメラ行列を含むメタデータを用意する。

## 実行条件

- READMEではUbuntu 20.04.4 LTSでテスト。著者はRTX 2080 Ti 4枚で学習したと報告。単一GPU用設定もあるが、その性能は保証されていない。独自動画は600フレーム未満で、人物の前後など多くの部位が見えるものを推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CondaでPython 3.7環境を作成し、pip install -r requirements.txtを実行する。
2. READMEに従ってSMPLモデルを配置し、Chumpyオブジェクトを除去する。
3. 動画のPNGフレームとマスク、metadata.jsonをdataset/wild/monocularに配置する。
4. tools/prepare_wildでpython prepare_dataset.py --cfg wild.yamlを実行し、ルートに戻る。
5. python train.py --cfg configs/human_nerf/wild/monocular/adventure.yaml
6. python run.py --type freeview --cfg configs/human_nerf/wild/monocular/adventure.yaml freeview.frame_idx 128

## 変更履歴

- 2026-12-22: 初回登録
