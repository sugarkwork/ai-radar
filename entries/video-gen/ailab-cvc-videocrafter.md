---
name: "VideoCrafter"
genre: "video-gen"
url: "https://github.com/AILab-CVC/VideoCrafter"
repo: "AILab-CVC/VideoCrafter"
license: "unknown"
stars: 5124
language: "Python"
created: "2023-04-03"
updated: "2026-01-09"
forks: 416
open_issues: 77
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 179837
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載ではVideoCrafter1/2のモデルチェックポイントは別途ダウンロードが必要です。リポジトリのライセンスはGitHub API上でunknownで、README添付範囲にもライセンス条件の記載がありません。モデルごとの利用条件は各配布ページで確認してください。生成品質や実用性は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137249150408483182"]
fetched_at: "2026-12-28T00:05:06.998994+00:00"
---

# VideoCrafter

## 出来ること

- 公式READMEは、動画生成・編集用ツールボックスとして、Text-to-VideoとImage-to-Videoモデルを含むと説明しています。VideoCrafter1/2のチェックポイントと解像度を掲載しています。

## 目的・背景

- READMEはVideoCrafter2について、限られたデータで高品質な動画拡散モデルを目指す研究プロジェクトと説明しています。品質や改善効果は作者の説明であり、独立検証はありません。

## 依存関係

- READMEのセットアップ例は、Anaconda環境でPython 3.8.5を作成し、`pip install -r requirements.txt`を実行します。

## 実行条件

- README記載の推論手順では、利用するT2VまたはI2Vの事前学習済みチェックポイントを取得して指定ディレクトリに配置します。ローカルGradioデモにもT2VとI2Vのモデルが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- T2VではVideoCrafter2のチェックポイントを`checkpoints/base_512_v2/model.ckpt`に置き、`sh scripts/run_text2video.sh`を実行します。I2Vでは対応チェックポイントを`checkpoints/i2v_512_v1/model.ckpt`に置き、`sh scripts/run_image2video.sh`を実行します。ローカルデモはモデルを所定の場所に配置後、`python gradio_app.py`で起動する手順です。

## 変更履歴

- 2026-12-28: 初回登録
