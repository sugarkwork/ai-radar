---
name: "Prelude 9B Base"
genre: "other"
url: "https://huggingface.co/openeurollm/prelude-base"
model: "openeurollm/prelude-base"
license: "apache-2.0"
downloads: 8297
likes: 266
created: "2026-07-20"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "公式モデルカードは日本語を対応言語として列挙していないが、これだけでは日本語非対応とは判断できない。対応範囲は不明。公式カード記載の評価は提供者による報告で、独立評価ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:23:59.510261+00:00"
---

# Prelude 9B Base

## 出来ること

- OpenEuroLLMの公式モデルカードによると、Preludeはテキスト専用の密な自己回帰型ベースモデルで、基本的なテキスト生成に使える。カードにはTransformers、vLLM、SGLangでの利用例がある。モデルは未調整の次トークン予測モデルであり、指示追従型の会話機能を備えるとの記載はない。

## 目的・背景

- OpenEuroLLMはPreludeを研究開発や下流ファインチューニング用の基盤として説明している。カードではQwen 3アーキテクチャに沿ったモデルとされ、約10兆トークン、主に英語を含む35言語のデータで学習したと報告されている。これらは提供者の記述であり、独立実測ではない。

## 収録ファイル

- モデルカードは重み、複数のチェックポイント、学習データ、学習設定、評価結果を案内している。カードには学習コードとログへのリンクもある。学習データはプレアニーリング段階のものが利用可能で、アニーリング段階のデータは準備中と記載されている。ライセンスはApache 2.0。

## 実行条件

- モデルカードの例ではTransformersとAccelerateを使い、BF16でモデルを読み込む。Transformers 4.x（4.51以上）ではSentencePieceとprotobufも必要とされる。vLLMは0.33.0以上、SGLangは0.5.23以上のインストール例がある。必要なGPUメモリ等の具体的なハードウェア要件はカードに明記されていない。

対応言語: モデルカードが学習対象として列挙する35言語：アルバニア語、バスク語、ボスニア語、ブルガリア語、カタルーニャ語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ガリシア語、ドイツ語、ギリシャ語、ハンガリー語、アイスランド語、アイルランド語、イタリア語、ラトビア語、リトアニア語、マケドニア語、マルタ語、ノルウェー語、ポーランド語、ポルトガル語、ルーマニア語、セルビア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、トルコ語、ウクライナ語。日本語は列挙されていないため対応状況は不明。（出典: https://huggingface.co/openeurollm/prelude-base）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのTransformers例は、transformersとaccelerateをインストールし、AutoTokenizer.from_pretrained("openeurollm/prelude-base")とAutoModelForCausalLM.from_pretrained(..., dtype=torch.bfloat16, device_map="auto")でロードしてgenerateを呼び出す手順。サーバー利用例ではvLLMの「vllm serve openeurollm/prelude-base」またはSGLangの「python -m sglang.launch_server --model-path openeurollm/prelude-base」で起動する。これらは公式カードに記載された手順であり、ここでは実行・動作確認していない。

## 変更履歴

- 2026-12-15: 初回登録
