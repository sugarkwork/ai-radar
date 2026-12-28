---
name: "WeMM-Ecom-35B-A3B"
genre: "other"
url: "https://huggingface.co/tencent/WeMM-Ecom-35B-A3B"
model: "tencent/WeMM-Ecom-35B-A3B"
license: "apache-2.0"
downloads: 21641
likes: 29
created: "2026-11-18"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "モデル重みはApache-2.0。ただし公式ページは第三者コンポーネントに個別ライセンスが適用される場合があるとしており、LICENSE内の対象と条件を個別確認する必要がある。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125113700042608980"]
fetched_at: "2026-12-28T00:11:42.050672+00:00"
---

# WeMM-Ecom-35B-A3B

## 出来ること

- テキスト、画像、複数画像、動画を入力できるマルチモーダルMoEモデル。Instruct ModeとThinking Modeを切り替えられ、EC商品属性の理解などを想定した例のほか、一般的な視覚言語・推論タスクにも対応するとTencentは説明している。公式モデルカードの評価欄はEC系28ベンチマーク、一般能力64ベンチマークを掲載。比較スコアは配布者の報告であり、独立評価ではない。

## 目的・背景

- WeChat Vision（Tencent）が開発したWeMM-Ecomファミリーの35B-A3Bモデル。公式説明ではEC向けの細粒度理解と広範な視覚言語・推論能力を組み合わせる。

## 収録ファイル

- 公式配布はBF16 Safetensors。別のTencent公式Hugging FaceリポジトリにGGUF版があり、同ページはQ4_K_Mの言語モデル重みとF16のマルチモーダルプロジェクターを記載。元モデルページはFP8、GPTQ、GGUF形式も案内している。

## 実行条件

- 公式Quick StartのTransformers例はPython 3.11、transformers 5.2.0以上、accelerate、torch、torchvision、Pillowを使用し、モデルをBF16・device_map="auto"でロードする。vLLM例はPython 3.11環境とvLLM 0.31.0以上を案内。サービング例のコンテキストは32,768トークンで、ネイティブの262,144トークンを使う場合はコンテキスト長等の設定調整が必要。必要GPUメモリや対応GPUの最低要件は確認したページに明記されていない。

対応言語: Hugging Faceモデルカードの言語タグはChineseとEnglish。タグは利用者が入力・出力できる言語範囲の明示的仕様とは確認できないため、機能上の対応言語は不明。（出典: https://huggingface.co/tencent/WeMM-Ecom-35B-A3B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- TransformersではAutoProcessorとAutoModelForImageTextToText.from_pretrainedでロードし、processor.apply_chat_templateに画像またはテキストを含むmessagesを渡してmodel.generateを実行する。Thinking Modeはenable_thinking=True、Instruct ModeはFalseに設定する。公式ページにはvLLMおよびSGLangのOpenAI互換サーバー起動例もある。GGUF版の公式ページはllama.cppのllama serve / llama cli例を掲載。

## 変更履歴

- 2026-12-28: 初回登録
