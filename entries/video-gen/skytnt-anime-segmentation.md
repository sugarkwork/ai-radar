---
name: "Anime Segmentation"
genre: "video-gen"
url: "https://github.com/SkyTNT/anime-segmentation"
repo: "SkyTNT/anime-segmentation"
license: "Apache-2.0"
stars: 874
language: "Python"
created: "2022-08-14"
updated: "2025-05-21"
forks: 73
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14353
archived: false
flags: ["unverified"]
risk_notes: "PyTorchの導入が前提だが、READMEには必要なPyTorch版やハードウェア要件の指定がない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:38:40.901148+00:00"
---

# Anime Segmentation

## 出来ること

- アニメキャラクター画像をセグメンテーションし、推論結果を出力できる。READMEはISNet、U2Net、MODNet、InSPyReNetをサポートモデルとして挙げ、推論例ではチェックポイント、入力ディレクトリ、出力先、画像サイズを指定している。ONNX形式へのエクスポート例もある。

## 目的・背景

- READMEによると、データセットはAniSegとcharacter_bg_seg_dataを組み合わせ、DeepDanbooruによる整理後に手作業でアニメキャラクターのマスクを確認したもの。

## 依存関係

- PyTorchを先にインストールし、その後 `pip install -r requirements.txt` を実行するようREADMEに記載されている。

## 実行条件

- READMEにはPyTorchの導入が必要とある。必要なPyTorch版、OS、GPU要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推論例: `python inference.py --net isnet_is --ckpt path/to/isnet_is.ckpt --data-dir path/to/input_data --out out --img-size 1024 --only-matted`。学習済みモデルはREADMEからHugging Faceの配布ページへ案内されている。

## 変更履歴

- 2026-12-25: 初回登録
