---
name: "Ming-Image-0.2-Design"
genre: "image-gen"
url: "https://huggingface.co/inclusionAI/Ming-Image-0.2-Design"
model: "inclusionAI/Ming-Image-0.2-Design"
license: "mit"
downloads: 6787
likes: 546
created: "2026-11-25"
updated: "2026-12-01"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2126077366476898385"]
fetched_at: "2026-12-31T17:22:40Z"
---

# Ming-Image-0.2-Design

## 出来ること

- inclusionAIの公式説明では、UI、インフォグラフィック、ポスターなど、文字やレイアウトを含むビジュアルデザインを生成する6Bの画像生成モデル。EC向けヒーロー画像、UIデザイン案、空間デザイン画像を用途例として挙げ、複雑な構図・ライティング・文字描画を改善したと説明している。これらは作者の説明であり、独立評価ではない。

## 目的・背景

- デザイン用途の画像生成向けに公開されたMing Imageシリーズのモデル。公式READMEは、テキストを含むレイアウトやデザイン案の生成を主な用途としている。

## 収録ファイル

- Hugging Faceのモデルリポジトリには、モデル関連ディレクトリ（assets、connector、mllm、mlp、scheduler、transformer、vae）、設定ファイル、README、LICENSEなどが掲載されている。モデルリポジトリの表示サイズは52.9 GB。

## 実行条件

- 公式READMEの推奨設定は、既定サイズ2048×2048、サンプリング12ステップ、CFG 1.0、BF16。作者が検証した構成はCUDA GPU 1基・VRAM 80 GiB。1024×1024はより速い生成向けとして記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、作者のMing-Image推論コードから `python infer.py --model inclusionAI/Ming-Image-0.2-Design --task text-to-image --prompt <prompt> --width 2048 --height 2048 --output-dir outputs/t2i` の形で実行する。READMEはvLLM-Omniを推論サービング用フレームワークとして推奨している。

## 変更履歴

- 2026-12-31: 初回登録
