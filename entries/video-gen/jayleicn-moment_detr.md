---
name: "Moment-DETR"
genre: "video-gen"
url: "https://github.com/jayleicn/moment_detr"
repo: "jayleicn/moment_detr"
license: "MIT"
stars: 359
language: "Python"
created: "2021-07-20"
updated: "2026-03-09"
forks: 57
open_issues: 47
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37779
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はチャット急増・叫び声・笑い声・顔カメラ反応を検出して配信の見どころを自動順位付けすると説明するが、READMEが説明するのは自然言語クエリに基づく動画区間・saliency scoreの予測であり、投稿の機能説明を確認できない。 元投稿の自動クリップ候補検出の説明はREADMEで確認できず、Moment-DETRは自然言語クエリによる動画区間・saliency予測として記載。README記載の環境・性能説明は作者による説明で、独立した再現確認はしていない。独自動画での推論には特徴抽出用ライブラリ等が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:24:57.877365+00:00"
---

# Moment-DETR

## 出来ること

- 自然言語クエリを入力として、動画内の該当区間の座標と saliency score を予測する。READMEにはQVHighlightsでの学習・評価と、独自動画およびクエリで推論する手順がある。

## 目的・背景

- Moment-DETRは、自然言語クエリを使った動画内モーメント検索とハイライト検出向けのモデルとして紹介されている。元投稿が述べるチャットや音声・顔反応に基づく自動クリップ検出機能は、READMEからは確認できない。

## 依存関係

- README記載ではPython 3.7、PyTorch（テストした版は1.9.0）、torchvision、torchaudio、CUDA Toolkit 11.0、およびtqdm、ipython、easydict、tensorboard、tabulate、scikit-learn、pandasを使用する。独自動画の推論には追加でffmpeg-python、ftfy、regexが必要とされる。

## 実行条件

- READMEはPyTorch等の依存関係を導入後、特徴ファイルを準備して学習・推論する手順を示す。独自動画の例では、CLIP画像・テキスト特徴を使う学習済みチェックポイントを読み込み、動画と関連クエリを入力する。単一RTX 2080TiでQVHighlightsの学習が4時間以内に完了するという記載は作者の説明であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEに記載された依存関係を導入する。独自動画で試す場合は `pip install ffmpeg-python ftfy regex` を追加してから `PYTHONPATH=$PYTHONPATH:. python run_on_video/run.py` を実行する。READMEの例は同梱動画・クエリ・チェックポイントを使用する。

## 変更履歴

- 2026-12-27: 初回登録
