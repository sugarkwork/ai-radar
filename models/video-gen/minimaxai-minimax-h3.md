---
name: "MiniMax-H3"
genre: "video-gen"
url: "https://huggingface.co/MiniMaxAI/MiniMax-H3"
model: "MiniMaxAI/MiniMax-H3"
license: "other"
downloads: 6926333
likes: 7618
created: "2026-07-28"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "投稿は剪枝FP8構成で48GB単体に載ると述べていますが、公式モデルカードのローカル展開チェックポイントはBF16で、SGLangの掲載例は4 GPUを指定しています。投稿の剪枝FP8構成が公式配布物に該当するか、また48GB単体で実行できるかは確認できていません。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-23T15:17:16Z"
---

# MiniMax-H3

## 出来ること

- 公式モデルカードでは、テキスト・画像・動画・音声を含むマルチモーダル入力の理解と、映像とステレオ音声の生成を説明しています。出力は4〜15秒、24 FPS、32 kHzステレオ音声。2K出力にはH3-Regenerate-2Kを使う構成ですが、このモジュールはモデルカード上で未公開とされ、公式APIを使うワークフローが案内されています。

## 目的・背景

- H3はH3-Context-IR、H3-Base、H3-Regenerate-2Kからなるシステムとして説明されています。公開済みのローカルチェックポイントで検証できる出力は768pで、2Kワークフローには公式APIも必要です。

## 収録ファイル

- 公式リポジトリはFL2VAとRef2VAのチェックポイントを含み、各タスク系の構成にprocessor、tokenizer、text_encoder、transformer、visual_vae、audio_vaeが含まれると記載されています。

## 実行条件

- 公式モデルカードのローカル展開チェックポイントはBF16です。SGLangの掲載起動例は4 GPUを指定しています。Diffusersでは公式カードに `pip install -U diffusers transformers accelerate` と `DiffusionPipeline.from_pretrained("MiniMaxAI/MiniMax-H3", dtype=torch.bfloat16, device_map="cuda")` の例があります。投稿にある剪枝FP8・48GB単体構成は公式カードで確認できませんでした。

対応言語: 公式モデルカードは安定サポート言語としてアラビア語、中国語、英語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、ロシア語、スペイン語の11言語を記載。追加言語も程度の差はあるがサポートすると説明。（出典: https://huggingface.co/MiniMaxAI/MiniMax-H3）
日本語対応: 公式資料では日本語を安定サポートする対話言語の一つとして列挙。（出典: https://huggingface.co/MiniMaxAI/MiniMax-H3）

## 使い方

- 公式モデルカードの案内では、元チェックポイントを使う場合は `hf download MiniMaxAI/MiniMax-H3 model_index.json "FL2VA/*" --local-dir MiniMax-H3` のようにタスク系を指定して取得します。SGLangでは `sglang serve --model-path MiniMaxAI/MiniMax-H3 --num-gpus 4 --ulysses-degree 4 --performance-mode speed --host 0.0.0.0 --port 30010 --model-variant fl2va` を例示しています。Diffusers利用者は `ModularPipeline.from_pretrained("MiniMaxAI/MiniMax-H3")` で必要な構成要素を取得すると説明されています。

## 変更履歴

- 2026-12-23: 初回登録
