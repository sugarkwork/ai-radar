---
name: "Ideogram 4.6 Dev fp8"
genre: "image-gen"
url: "https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-fp8"
model: "ideogram-ai/Ideogram-4.6-dev-fp8"
license: "other"
downloads: 5026
likes: 85
created: "2026-12-02"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "商用利用は年間収益が100万米ドル未満などライセンス条件付きで、モデル/APIサービス提供は別途許諾が必要。投稿にあるベンチマーク値はホスト版Precise Editの評価であり、このfp8モデルの独立した実測値ではない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mingzi206/status/2130727922407465077"]
fetched_at: "2026-12-28T09:44:09.449152+00:00"
---

# Ideogram 4.6 Dev fp8

## 出来ること

- 自然言語または構造化JSONの指示で画像を編集し、テキストから画像を生成する9.3Bパラメータのモデル。公式資料では、参照画像を使った複数回の編集、境界ボックスによる配置指定、最大4096×4096の出力に対応すると説明されています。fp8重みは21 GBで、公式資料は量子化版が単一の24 GB GPUに収まるとしています。

## 目的・背景

- Ideogram 4.6のオープンウェイト版として公開され、ローカル実行やファインチューニングを想定したモデルです。ホスト版のPrecise Editにはオープン版に含まれないシステムがあり、同一の指示でも結果が異なる場合があると公式ページに記載されています。

## 収録ファイル

- このfp8リポジトリはモデル重みの配布先です。READMEによると、ダウンロードサイズにはテキストエンコーダー、VAE、2.9 GBのmagic-prompt LoRAが含まれます。実行コードは別の公式GitHubリポジトリから取得します。

## 実行条件

- 公式READMEの手順は、利用するハードウェアに合わせたPyTorchとtorchvisionの導入、公式コードリポジトリのインストール、Hugging Face上でのライセンス同意とアクセストークンによる認証を求めます。重みはゲート付きです。READMEのModel Zooではfp8版のDiffusers対応を「No」と記載しています。fp8/nf4量子化版は単一24 GB GPUに収まるとの説明がありますが、実機での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、公式コードをインストールして `run_inference.py` に編集指示、`--reference-image`、`--output` を指定します。編集を続けるには、直前の出力を次の `--reference-image` に渡します。テキストから生成する場合は参照画像を省き、`--width` と `--height` を指定します。デフォルトでは自然言語プロンプトをmagic-promptが構造化キャプションに書き換えます。

## 変更履歴

- 2026-12-28: 初回登録
