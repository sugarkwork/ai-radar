---
name: "Inkling 2 Mini"
genre: "model-serving"
url: "https://huggingface.co/thinkingmachines/Inkling-2-Mini"
model: "thinkingmachines/Inkling-2-Mini"
license: "apache-2.0"
downloads: 530740
likes: 4889
created: "2026-11-17"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "「Qwen 3.8 27Bを上回る」という投稿の性能比較は、確認した公式モデルカードから裏付けられないため掲載しない。公式ページのベンチマーク値は配布者による報告。日本語を含む具体的な対応言語は明記されておらず不明。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2123873288749474266"]
fetched_at: "2026-12-26T04:31:07Z"
---

# Inkling 2 Mini

## 出来ること

- テキストと画像を入力し、テキストを出力するマルチモーダルモデル。公式モデルカードは、会話、指示追従、画像を含む自然言語タスク、コーディング支援、ツール利用・エージェント、チャットボット、RAGへの利用を想定用途として挙げている。

## 目的・背景

- Thinking Machines Labが研究、ファインチューニング、下流製品への統合向けに公開したオープンウェイトモデル。公式説明では、24層のデコーダーのうち中間12層を共有重みで3回実行するループ構造を採用。総パラメータ数は26.4B、通常のactive値は3.4Bで、ループ込みの実効active値はtokenあたり5.4Bと記載されている。

## 収録ファイル

- Hugging Face上でモデル重みを配布。公式モデルカードによると、NVFP4とMXFP8の混合精度を含む単一チェックポイントで約20GB。

## 実行条件

- 公式モデルカードはNVIDIA DGX Spark 1台、または32GB以上のメモリを持つApple Siliconを対応例として掲載し、その他のGPU等ではVRAM 32GB以上を推奨。Hugging Face Transformers、SGLang、vLLMなどの推論経路を案内している。

対応言語: 公式モデルカードの言語記載はEnglishおよびgeneral multilingual support。具体的な言語一覧はなく、日本語対応は確認できない。（出典: https://huggingface.co/thinkingmachines/Inkling-2-Mini）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードにはvLLMをpipで導入して `vllm serve "thinkingmachines/Inkling-2-Mini"` を実行し、OpenAI互換のchat completions APIへテキストと画像を含むリクエストを送る例がある。Hugging Face Transformers公式ドキュメントにも、pipelineまたはAutoProcessor/AutoModelForMultimodalLMを使う画像・テキスト入力のコード例が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
