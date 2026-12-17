---
name: "AnimateDiff"
genre: "video-gen"
url: "https://github.com/guoyww/AnimateDiff"
repo: "guoyww/AnimateDiff"
license: "Apache-2.0"
stars: 12317
language: "Python"
created: "2023-06-17"
updated: "2024-07-31"
forks: 1117
open_issues: 320
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 61812
archived: false
flags: ["unverified"]
risk_notes: "投稿の「$0ですべて無料」という料金の主張はREADMEでは確認できません。実際の利用料金や必要な計算資源の費用は不明です。初回実行時にチェックポイントを自動ダウンロードするとREADMEに記載されています。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/heybhumi_/status/2133034354582659127"]
fetched_at: "2026-12-17T05:19:51.972609+00:00"
---

# AnimateDiff

## 出来ること

- 公式READMEは、AnimateDiffをコミュニティのテキスト画像生成モデルに追加学習なしで適用し、アニメーション生成に使うモジュールと説明しています。コミュニティモデルによる生成、MotionLoRAによる動きの制御、SparseCtrlによるRGB画像またはスケッチ入力での制御例を掲載しています。READMEはv3の制約として、小さなちらつきや一般的なテキスト動画生成での画質の限界を挙げています。

## 目的・背景

- READMEによると、AnimateDiffはStable Diffusion系モデルに適用できる動きの事前情報を学習し、特定のモデルごとの追加学習なしにアニメーション生成を可能にすることを目指しています。

## 依存関係

- READMEの手順ではGitとPythonのpipを使い、リポジトリをcloneしてrequirements.txtから依存関係をインストールします。実行時にはチェックポイントが自動ダウンロードされると記載されています。個別の依存パッケージや必要なハードウェア条件は、添付READMEの該当記載からは確認できません。

## 実行条件

- READMEはmainブランチがStable Diffusion v1.5向けで、Stable Diffusion XLにはsdxl-betaブランチを案内しています。Gradioデモはpython -u app.pyで起動し、既定ではlocalhost:7860で動作すると記載されています。必要なOS、Pythonのバージョン、ハードウェア要件はREADMEの確認範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: 1) git clone https://github.com/guoyww/AnimateDiff.git 2) cd AnimateDiff 3) pip install -r requirements.txt 4) 例として python -m scripts.animate --config configs/prompts/1_animate/1_1_animate_RealisticVision.yaml を実行します。出力先はsamples/と記載されています。Gradioデモを使う場合は python -u app.py を実行します。手順の実用性・再現性は独立に確認していません。

## 変更履歴

- 2026-12-17: 初回登録
