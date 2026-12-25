---
name: "ElasticDino"
genre: "other"
url: "https://github.com/odusseys/ElasticDino"
flags: ["unverified"]
risk_notes: "DINOv3の利用にはMetaのアクセス条件への同意と認証が必要。リポジトリのライセンスは取得済み情報では不明。no-reg版は本番利用非推奨と作者が記載。 GitHub APIでライセンスを確認できていません。"
repo: "odusseys/ElasticDino"
stars: 4
forks: 0
open_issues: 0
size_kb: 79821
language: "Jupyter Notebook"
created: "2025-05-14"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123363655974572171"]
fetched_at: "2026-12-25T02:05:11.541722+00:00"
---

# ElasticDino

## 出来ること

- READMEではDINOv2・DINOv3のSmall版を使った画像特徴の取得例を提供する。掲載例の出力形状は (1, 384, 256, 256)。RGB画像またはPyTorchテンソルを入力でき、出力には常にバッチ次元が残る。

## 目的・背景

- 画像の特徴を空間的に細かく扱うためのモデル。作者はDINOv2・DINOv3向けの学習済みモデルを公開している。no-reg版は論文の一部の比較実験用で、本番利用は非推奨とされる。

## 依存関係

- torch、torchvision、huggingface_hub、pillow、transformers>=4.57,<5。DINOv2は初回利用時にPyTorch Hubから取得する。DINOv3にはMetaのゲート付き重みへのアクセスが必要。

## 実行条件

- Python仮想環境を使用する。READMEの例ではCUDAが利用可能ならCUDA、そうでなければCPUを選択する。入力はRGBのPIL画像、または (3,H,W)・(B,3,H,W) のテンソル。uint8は0〜255、浮動小数点は0〜1。非正方形画像は警告付きで中央に切り抜かれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境で `pip install torch torchvision huggingface_hub pillow 'transformers>=4.57,<5'` を実行する。DINOv3を使う場合はMetaの条件に同意し、`hf auth login` または from_pretrained へのトークン指定で認証する。`from elasticdino.model.elasticdino import ElasticDino` を読み込み、`ElasticDino.from_pretrained("odusseys/elasticdino-3-32-S").to(device).eval()` でモデルを取得する。RGB画像を torch.inference_mode() 内で model(image) に渡す。

## 変更履歴

- 2026-12-25: 初回登録
