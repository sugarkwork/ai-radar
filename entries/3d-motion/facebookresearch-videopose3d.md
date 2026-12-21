---
name: "VideoPose3D"
genre: "3d-motion"
url: "https://github.com/facebookresearch/VideoPose3D"
repo: "facebookresearch/VideoPose3D"
license: "unknown"
stars: 4068
language: "Python"
created: "2018-10-18"
updated: "2022-12-10"
forks: 789
open_issues: 161
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9757
archived: true
flags: ["unverified"]
risk_notes: "READMEはCC BY-NCと記載。第三者データセットには個別のライセンスが適用される。独自動画の推論は実験的機能。掲載精度は作者の報告値。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134612281245962562"]
fetched_at: "2026-12-21T00:08:53.826243+00:00"
---

# VideoPose3D

## 出来ること

- 動画の2D姿勢検出結果から3D関節位置を推定する。学習済みモデルの評価、学習、半教師あり学習、予測のGIF・MP4可視化を提供する。独自動画への推論は実験的機能。

## 目的・背景

- CVPR 2019の研究実装。時間方向の畳み込みを利用する3D姿勢推定を扱う。作者はHuman3.6MでCPN検出とMask R-CNNの境界ボックスを用い、Protocol 1で46.8 mmと報告している。

## 依存関係

- Python 3以上、PyTorch 0.4.0以上。可視化にはMatplotlib、MP4出力にはffmpeg、GIF出力にはImageMagickが必要。HumanEva-Iの変換にはMATLABを使用する。

## 実行条件

- 対象データセットと対応する2D検出結果を準備する。評価には対応する学習済みモデルが必要。可視化には元動画を使用する。OS要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いHuman3.6MとCPN検出結果を配置し、学習済みモデルをcheckpoint/に保存する。評価コマンドは以下。
```sh
python run.py -k cpn_ft_h36m_dbb -arc 3,3,3,3,3 -c checkpoint --evaluate pretrained_h36m_cpn.bin
```

## 変更履歴

- 2026-12-21: 初回登録
