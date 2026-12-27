---
name: "OpenCLIP"
genre: "other"
url: "https://github.com/mlfoundations/open_clip"
repo: "mlfoundations/open_clip"
license: "unknown"
stars: 14345
language: "Python"
created: "2021-07-28"
updated: "2026-12-27"
forks: 1393
open_issues: 42
commits_30d: 68
commit_cadence: "daily"
commits_90d: 100
size_kb: 17761
archived: false
flags: ["unverified"]
risk_notes: "元投稿の「チャット急増、叫び声、笑い声、顔カメラ反応から配信の見どころを検出する20リポジトリ」という説明は、添付READMEでは確認できない。READMEが説明するのはOpenCLIPの画像・テキストおよび音声・テキスト関連機能。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:24:50.874632+00:00"
---

# OpenCLIP

## 出来ること

- CLIPによる画像・テキスト処理と、CLAPなどの音声・テキストモデルを扱う。READMEには、事前学習済みモデルで画像と候補テキストの特徴量を計算し、類似度に基づく確率を出す例がある。

## 目的・背景

- OpenAI CLIPのオープンソース実装として案内されている。READMEでは、複数のデータセットと計算規模で学習したモデルや、事前学習済みモデル群を紹介している。

## 依存関係

- README記載の基本要件はPython 3.9以上、PyTorch 2.6以上。モデルによってはtimm画像エンコーダー用にtimm、transformersトークナイザー用にtransformersが必要。Python版に合うPyTorchとtorchvisionを導入するよう案内されている。

## 実行条件

- READMEの例では`pip install open_clip_torch`で導入し、`open_clip.create_model_and_transforms`でモデルを作成する。推論例は画像を前処理し、画像・テキスト特徴量を正規化して類似度を計算する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`open_clip_torch`をインストールし、Pythonから`open_clip`と`torch`、PILを読み込む。`create_model_and_transforms`でモデルと前処理を取得し、`get_tokenizer`でトークナイザーを用意して画像と候補テキストの特徴量を計算する。GPU利用例では`torch.autocast("cuda")`を使用している。

## 変更履歴

- 2026-12-27: 初回登録
