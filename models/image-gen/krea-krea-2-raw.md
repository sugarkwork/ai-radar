---
name: "Krea 2 Raw"
genre: "image-gen"
url: "https://huggingface.co/krea/Krea-2-Raw"
model: "krea/Krea-2-Raw"
license: "other"
flags: ["unverified"]
risk_notes: "Rawは公式READMEで推論用途に推奨されていません。公式はファインチューニングやLoRA学習向けのベースモデルとして案内しています。Hugging Face上の重み取得にはログイン、氏名・メールアドレス・会社名の入力、ライセンス同意が必要です。実機での動作や品質は未検証です。"
downloads: 100599
likes: 1700
created: "2026-06-18"
updated: "2026-07-24"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132774662287569185"]
fetched_at: "2026-12-26T12:09:01Z"
---

# Krea 2 Raw

## 出来ること

- 自然言語のプロンプトから画像を生成するKrea 2のRawチェックポイント。公式はRawをファインチューニング、post-training、LoRA学習向けのベースモデルとして説明し、学習したLoRAをTurboで使う例を案内しています。

## 目的・背景

- Krea公式によると、Rawは追加のpost-trainingやfine-tuning前のベースチェックポイントです。推論にはTurboを使い、RawをLoRA学習に使う構成が推奨されています。

## 収録ファイル

- Hugging Face配布ページにRawのSafetensors重みとモデルカード／READMEがあります。重みへのアクセスはゲート付きです。

## 実行条件

- 公式推論コードではuv環境を用意して `uv sync` を実行し、取得した重みのパスを `OSS_RAW` に設定します。Rawの例は1024解像度までの学習設定に対して52 steps、CFG 3.5です。Diffusers経由の例ではDiffusersをソースから導入し、PyTorchとCUDAを使います。具体的な必要VRAMや対応OSは確認した資料に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリの手順では、RawのSafetensorsを取得して `OSS_RAW` にパスを設定し、`uv run inference.py "a fox walking in the snow" --checkpoint oss_raw --steps 52 --cfg 3.5` のように実行します。公式READMEはRawを推論用途に推奨していないため、通常の生成にはTurboを使う案内です。

## 変更履歴

- 2026-12-26: 初回登録
