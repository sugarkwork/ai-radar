---
name: "AnimeGAN"
genre: "image-gen"
url: "https://github.com/TachibanaYoshino/AnimeGAN"
repo: "TachibanaYoshino/AnimeGAN"
license: "unknown"
stars: 4621
language: "Python"
created: "2019-07-15"
updated: "2022-08-03"
forks: 665
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 273028
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134052336356229311"]
fetched_at: "2026-12-23T04:30:38.636076+00:00"
---

# AnimeGAN

## 出来ること

- READMEでは、写真をアニメ風に変換する推論、動画変換、モデル学習を案内している。写真・動画変換の効果や掲載作例は作者による説明・提示であり、独立した実測ではない。

## 目的・背景

- AnimeGANのTensorFlow実装として紹介されている。READMEには、論文へのリンクとAnimeGANv2、AnimeGANv3など別版への案内がある。本項目は対象リポジトリのREADME記載に限定する。

## 依存関係

- README記載: Python 3.7、tensorflow-gpu 1.15.0、OpenCV、tqdm、NumPy。globとargparseもRequirementsに列挙されている。

## 実行条件

- READMEの例ではTensorFlow GPU環境としてUbuntu、GPU 2080Ti、CUDA 10.0.130、cuDNN 7.6.0が示されている。これはREADME記載の環境例であり、他環境での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 推論例: `python test.py --checkpoint_dir checkpoint/generator_Hayao_weight --test_dir dataset/test/real --style_name H`。動画変換例: `python video2anime.py --video video/input/お花見.mp4 --checkpoint_dir ./checkpoint/generator_Hayao_weight`。READMEは学習済みモデルも案内している。実用・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録
