---
name: "Hy-MT3-30B-A3B"
genre: "other"
url: "https://huggingface.co/tencent/Hy-MT3-30B-A3B"
model: "tencent/Hy-MT3-30B-A3B"
license: "apache-2.0"
downloads: 10034
likes: 633
created: "2026-11-17"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "投稿にある128GBメモリのMac／48～96GB VRAMのPCという推奨構成は、このモデルカードでは確認できない。モデルカード記載のモデル規模は30B params。必要メモリや投稿の構成での動作可否は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:37:32Z"
---

# Hy-MT3-30B-A3B

## 出来ること

- Tencentのモデルカードによると、Hy-MT3は多言語翻訳モデル群で、Hy-MT3-30B-A3Bは30B-A3BのMoEモデル。翻訳指示の例として、用語・文体・背景情報の指定や、プレースホルダーを保持する翻訳、構造化データの表示テキストだけを翻訳する手順を掲載している。モデルカードはHy-MT3の対応言語を102言語と説明し、日本語も一覧に含める。品質比較や誤訳等の改善率はTencentによる評価・主張であり、ここで独立検証した結果ではない。

## 目的・背景

- 投稿者は、個人AIワークステーション向けの文書翻訳モデルとして本モデルを紹介している。公式モデルカードはHy-MT3を多言語翻訳モデルとして説明し、翻訳手順例と推論設定を掲載している。

## 収録ファイル

- Hugging Faceのモデルリポジトリにあるモデルカードおよびモデルファイル。公式カードからは同系列のFP8版とGGUF版へのリンクも案内されているが、それらは別モデルリポジトリであり、ここでは対象に含めない。

## 実行条件

- 公式カードにはTransformersでの読み込み例があり、Transformers 5.6.0以上を指定。例ではPyTorch、AutoTokenizer、AutoModelForCausalLMを使い、bfloat16、device_map="auto"、trust_remote_code=Trueを指定している。カードは最大コンテキスト8192、30B-A3B向け推奨生成設定も掲載。必要メモリや投稿記載の各PC構成での動作可否は不明。

対応言語: 公式モデルカードはHy-MT3の対応言語を102言語と説明。日本語を含む。モデルカード上の言語一覧はHy-MT2からの33言語、方言等5言語、新規64言語に分けて記載されている。（出典: https://huggingface.co/tencent/Hy-MT3-30B-A3B）
日本語対応: 対応。公式モデルカードのHy-MT2から継続対応する言語一覧にJapanese（ja）が記載されている。（出典: https://huggingface.co/tencent/Hy-MT3-30B-A3B）

## 使い方

- 公式カードのTransformers例では、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、翻訳指示を含むユーザーメッセージをchat templateに渡してgenerateを実行する。30B-A3B向け推奨値としてtemperature 0.7、top_p 1.0、top_k -1、repetition_penalty 1.0、max_tokens 4096を掲載。カードにはvLLMおよびSGLangでのサーバー起動例もある。

## 変更履歴

- 2026-12-27: 初回登録
