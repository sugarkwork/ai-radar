---
name: "Ideogram 4.6 Dev"
genre: "image-gen"
url: "https://huggingface.co/ideogram-ai/Ideogram-4.6-dev"
model: "ideogram-ai/Ideogram-4.6-dev"
license: "other"
flags: ["unverified"]
risk_notes: "24 GB GPUでの動作と編集品質は作者の説明に基づく。ランキングは2026年12月9日の特定設定での結果。他条件での優位性や非編集部分の完全な保持は保証されない。"
downloads: 10746
likes: 1443
created: "2026-12-01"
updated: "2026-12-09"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134905101546606943"]
fetched_at: "2026-12-21T14:47:51Z"
---

# Ideogram 4.6 Dev

## 出来ること

- [公式モデルカード](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)によると、文章からの画像生成、参照画像を使った編集、複数画像の要素の合成に対応。編集結果を次の参照画像にして連続編集できる。非編集部分の維持を目指すが、完全な保持は保証されない。

## 目的・背景

- Ideogramが公開した9.3Bの画像生成・編集モデル。34層の単一ストリーム構成で、Qwen3-VL-8B-Instructを理解用エンコーダーとして使用する。[公式README](https://github.com/ideogram-oss/ideogram4.6)は12ステップ、classifier-free guidanceなしの推論を説明している。作者によると、Rapidataの2026年12月9日付の連続画像編集ランキングで、Precise Edit・High Quality設定のスコアは1,818±29だった。

## 収録ファイル

- [公式モデル表](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)のbf16版はダウンロードサイズ38 GB。テキストエンコーダー、VAE、2.9 GBのMagic Prompt LoRAを含む。別配布のfp8版は21 GB、nf4版は14 GB。コードはApache-2.0、重みはIdeogram 4.6 Non-Commercialライセンス。公式READMEによると関連会社を含む年間売上100万米ドル未満の商用利用を許容し、第三者向けAPI・ホスティングは別契約が必要。

## 実行条件

- 公式READMEはPyTorchとtorchvisionを環境に合わせて導入するよう案内し、CUDA、ROCm、Apple Silicon、CPUを列挙している。モデル表ではbf16はDiffusers対応、fp8・nf4は非対応、nf4はCUDA・ROCm対応。量子化版が24 GB GPUに収まるという説明は作者によるもの。HFの利用条件への同意と認証が必要。コードのライセンスと重みの利用条件は別。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- [公式README](https://github.com/ideogram-oss/ideogram4.6)の手順。
1. 対象モデルのHFページで利用条件を確認し、アクセスに同意する。トークンを作成して `hf auth login` を実行する。
2. PyTorchとtorchvisionを導入後、`git clone https://github.com/ideogram-oss/ideogram4.6`、`cd ideogram4.6`、`pip install .` の順で準備する。
3. `python run_inference.py --prompt "change the coat to deep green, keep everything else the same" --reference-image portrait.png --output edited.png` で編集する。次の編集ではedited.pngを参照画像に指定する。
4. 文章からの生成では参照画像を省き、`--width 1024 --height 1024` を指定する。既定のMagic PromptはQwen3-VLとLoRAで文章を構造化する。無効化には `--no-magic-prompt` を使う。
5. Hiveの審査にはテキスト用・画像用のキーが必要。未設定の審査は省略され、警告が出る。審査時には対象データがHiveに送信される。

## 変更履歴

- 2026-12-22: 初回登録
