---
name: "CodeFormer"
genre: "image-gen"
url: "https://github.com/sczhou/CodeFormer"
repo: "sczhou/CodeFormer"
license: "unknown"
stars: 18306
language: "Python"
created: "2022-06-21"
updated: "2025-11-18"
forks: 3733
open_issues: 285
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 17633
archived: false
flags: ["unverified"]
risk_notes: "READMEはモデルの再配布と利用をNTU S-Lab License 1.0に従うよう案内しています。具体的な利用条件の詳細はここでは確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Y0urDumble/status/2124936665198137559"]
fetched_at: "2026-12-27T16:27:27.571570+00:00"
---

# CodeFormer

## 出来ること

- 公式READMEでは、顔画像の修復、白黒・退色写真の着色、顔のインペインティング、画像全体の強調、動画処理を案内しています。README記載の機能説明であり、ここで独立した画質評価はしていません。

## 目的・背景

- Codebook Lookup Transformerを用いた盲目的な顔修復プロジェクトとして公開されています。READMEには論文とプロジェクトページへのリンクがあります。

## 依存関係

- README記載の要件はPyTorch 1.7.1以上、CUDA 10.1以上、およびrequirements.txt内のパッケージです。dlibは顔検出または顔の切り出しに使う場合の任意依存として記載されています。

## 実行条件

- READMEの環境例はPython 3.8のconda環境です。事前学習済みモデルを指定フォルダへ用意し、画像または動画のパスを指定して推論します。動画処理ではWindows/Mac利用者向けにffmpegのインストール案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/sczhou/CodeFormer` で取得し、READMEのconda環境作成・依存パッケージ導入手順を実行。2. README記載の配布先またはダウンロードスクリプトでCodeFormerとfacelibの事前学習済みモデルを配置。3. 顔画像には `python inference_codeformer.py -w 0.5 --has_aligned --input_path [画像またはフォルダ]`、画像全体には `python inference_codeformer.py -w 0.7 --input_path [画像またはフォルダ]` を実行。

## 変更履歴

- 2026-12-27: 初回登録
