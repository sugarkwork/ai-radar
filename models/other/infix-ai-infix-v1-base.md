---
name: "InfiX-V1-base"
genre: "other"
url: "https://huggingface.co/InfiX-ai/InfiX-V1-base"
model: "InfiX-ai/InfiX-V1-base"
license: "mit"
flags: ["unverified"]
risk_notes: "モデルカード記載の利用手順や性能・効率の主張は独立に再現・実測していない。実用性、再現性、および提示された評価結果の妥当性は未確認。総パラメータ約209Bのモデルであり、実行に必要な具体的なハードウェア要件はモデルカードに明記されていない。"
downloads: 6184
likes: 1077
created: "2026-11-20"
updated: "2026-12-10"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:27:57.319056+00:00"
---

# InfiX-V1-base

## 出来ること

- InfiX公式モデルカードは、本モデルをInfiX-V1の事前学習済みベースモデルと説明し、継続事前学習、ドメイン適応、事後学習の研究用途を挙げています。Transformers、vLLM、SGLangを使うロードまたはサービング手順が掲載されています。

## 目的・背景

- モデルカードによると、InfiX-V1は総パラメータ209B、トークンあたり14B活性化のMoE言語モデルで、13.36Tトークンで事前学習されています。学習方式や効率・評価に関する記述は提供者の説明・報告です。投稿者も、独自モデルの追加学習に使えるベースモデルとして紹介しています。

## 収録ファイル

- モデルリポジトリにはBF16・F32のSafetensors重み、README、LICENSE、設定ファイル、技術レポートPDFが掲載されています。モデルカードの一覧では重みは複数の分割ファイルで構成されています。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLangでの利用例があります。Transformers例はtransformersとaccelerate、vLLM例はvllm、SGLang例はsglangのインストールを案内しています。Docker例ではGPU利用の指定がありますが、最低GPUメモリなどの具体的なハードウェア要件は確認できませんでした。

対応言語: 学習データについて中国語と英語を記載。モデルが利用者向けの入出力で対応する自然言語の範囲は、この記載だけからは確定できない。（出典: https://huggingface.co/InfiX-ai/InfiX-V1-base）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、Transformersでpipeline("text-generation", model="InfiX-ai/InfiX-V1-base", trust_remote_code=True)を使う方法と、AutoModelForCausalLM.from_pretrained("InfiX-ai/InfiX-V1-base", trust_remote_code=True, device_map="auto")でロードする方法を示しています。また、vLLMのvllm serve "InfiX-ai/InfiX-V1-base"や、SGLangのlaunch_serverによるサービング例もあります。記載されたコードの実行確認はしていません。

## 変更履歴

- 2026-12-15: 初回登録
