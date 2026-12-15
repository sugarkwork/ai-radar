---
name: "Amazon Ergo"
genre: "coding-agent"
url: "https://huggingface.co/Amazon-FMR/Ergo"
model: "Amazon-FMR/Ergo"
license: "other"
flags: ["unverified"]
risk_notes: "MXFP4版の配布サイズは626 GB。READMEはSGLangとvLLMの対応を案内しているが、自前環境の具体的な最低ハードウェア要件は示していない。ベンチマーク値はAmazon FMRの報告で、独立実測とは限らない。カードは英語を言語タグに挙げているが、それだけでは利用可能な自然言語を確定できず、日本語対応範囲は不明。"
downloads: 54345
likes: 3175
created: "2026-11-23"
updated: "2026-12-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:29:35Z"
---

# Amazon Ergo

## 出来ること

- Amazon FMRはErgoをソフトウェア開発とエージェント型ワークフロー向けのオープンウェイト言語モデルと説明している。総パラメータ1.1兆、トークンあたり有効パラメータ550億のMoEで、コンテキスト長は1,048,576トークン、最大出力は131,072トークン。モデルカードには、画像・スクリーンショット・図表を読めないとある。掲載ベンチマーク値は配布者の報告であり、詳細な評価方法は公式告知を参照。

## 目的・背景

- Amazon FMRは、複雑で長時間にわたるソフトウェア開発やエージェント作業を対象として公開したと説明している。カードは、コーディングとエージェント用途に重点を置いたため一般知識・科学的推論では相対的に低い性能が予想されること、出力やコードに誤りがあり得ることも記載している。

## 収録ファイル

- 対象リポジトリはMXFP4版で、README記載のダウンロードサイズは626 GB。READMEはMXFP8版（1.17 TB）とBF16版（2.22 TB）を別リポジトリとして案内し、Transformersで推論または微調整する場合にはBF16チェックポイントを指定している。

## 実行条件

- 公式READMEは自前環境でのSGLangおよびvLLM対応を案内している。Transformersでの推論・微調整にはBF16版を指定している。READMEには具体的な最低ハードウェア要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、vLLMは `pip install vllm` の後に `vllm serve "Amazon-FMR/Ergo"` で起動し、OpenAI互換の `/v1/chat/completions` エンドポイントを利用する。SGLangは `pip install sglang` の後に `python3 -m sglang.launch_server --model-path "Amazon-FMR/Ergo" --host 0.0.0.0 --port 30000` で起動する。Transformersで推論・微調整する場合はREADME指定のBF16チェックポイントを使う。これらは公式README掲載の手順で、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
