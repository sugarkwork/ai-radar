---
name: "HumanML3D"
genre: "3d-motion"
url: "https://github.com/EricGuo5513/HumanML3D"
repo: "EricGuo5513/HumanML3D"
license: "MIT"
stars: 1590
language: "Python"
created: "2022-02-26"
updated: "2024-08-18"
forks: 144
open_issues: 112
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 136025
archived: false
flags: ["unverified"]
risk_notes: "The README says AMASS data cannot be redistributed and must be obtained through its own distribution process. It links KIT-ML files but does not state their licensing or reuse terms. The repository's MIT license does not establish the dataset's usage rights."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136850020859080941"]
fetched_at: "2026-12-27T03:13:52.974916+00:00"
---

# HumanML3D

## 出来ること

- READMEではHumanML3Dを、文章による説明が付いた3D人体動作データセットとして紹介しています。歩行・ジャンプなどの日常動作、スポーツ、アクロバット、ダンスを含むと説明されています。データには22関節のSMPL骨格に沿った動作位置・特徴量・テキスト説明などが含まれます。KIT-MLも関連データとして扱い、同じ手順で処理したデータへのアクセスを案内しています。

## 目的・背景

- HumanAct12とAMASSを組み合わせたデータセットとして公開されています。README記載の統計では、14,616動作と44,970件の説明があり、動作は20 fps、各クリップは2〜10秒です。動作を左右反転して説明中の語句も置き換えるデータ拡張についても記載されています。

## 依存関係

- READMEの代替インストール案内にはPython 3.7.10、NumPy、SciPy、PyTorch、Tqdm、Pandasが挙げられています。アニメーションにはMatplotlib 3.3.4とffmpeg 4.3.1、テキスト処理にはspaCy 2.3.4が記載されています。別途、AMASSで使われるExtended SMPL+Hモデルと、SMPL互換のDMPLモデルを取得して`./body_model/`に置く手順があります。

## 実行条件

- READMEは`conda env create -f environment.yaml`と`conda activate torch_render`で環境を作る手順を示しています。HumanML3Dの再構成にはAMASSデータが必要で、配布ポリシー上このリポジトリから直接配布できないと記載されています。KIT-MLのダウンロード先も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、README記載のconda環境を作成します。AMASSデータと指定されたSMPL+H・DMPLモデルを用意して`./body_model/`に配置し、`raw_pose_processing.ipynb`、`motion_representation.ipynb`、`cal_mean_variance.ipynb`の順に実行します。アニメーションが必要な場合は`animation.ipynb`も実行します。READMEは途中のdouble-check手順も確認するよう案内しています。

## 変更履歴

- 2026-12-27: 初回登録
