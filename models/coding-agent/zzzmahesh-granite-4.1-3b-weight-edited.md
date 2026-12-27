---
name: "granite-4.1-3b-weight-edited"
genre: "coding-agent"
url: "https://huggingface.co/zzzmahesh/granite-4.1-3b-weight-edited"
model: "zzzmahesh/granite-4.1-3b-weight-edited"
license: "apache-2.0"
downloads: 96
likes: 0
created: "2026-12-09"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "MBPP+とHumanEval+は失敗類型の選定時に複数回参照されており、400問の結果は配布者自身が単独では確立した結果でないと説明している。効果の対象はテスト呼び出しがあり関数シグネチャがないPythonプロンプト形式に限られ、他言語と推論形式は未評価。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131396587045654994"]
fetched_at: "2026-12-27T16:45:24Z"
---

# granite-4.1-3b-weight-edited

## 出来ること

- Pythonコード生成で、テスト呼び出しが指定する関数名と生成コードの関数名が食い違う失敗を減らすことを狙った重み編集済みモデル。配布者の評価ではMBPP+のpass@1は60.6%から68.0%に上昇し、HumanEval+は75.6%で変化なし。評価条件はbfloat16・CPU・greedy decoding・最大512トークンと記載されている。

## 目的・背景

- 配布者は、関数名の取り違えにより、ロジックが合っていてもテストに失敗する問題を対象にしたと説明している。ベースはibm-granite/granite-4.1-3bのrevision c065040。勾配更新、optimizer、LoRA、fine-tuningを使わず、6テンソルの46,068個の値を閉形式で編集したとのこと。配布元の説明では、テスト呼び出しはあるが関数シグネチャがプロンプトにない形式が対象で、アルゴリズムの改善はしていない。

## 収録ファイル

- Hugging Face上でSafetensors形式、3Bパラメータ、BF16として掲載。配布ページは編集箇所を記したwsp_edits.jsonにも言及している。

## 実行条件

- 配布ページにTransformersのpipelineまたはAutoTokenizer/AutoModelForCausalLMを使う例があり、Transformersとaccelerateの導入例も掲載。vLLM、SGLang、Docker Model Runnerの利用例もある。モデルページでは推論時の最低メモリ量や最低ハードウェア条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでは、配布ページの例に沿ってpipeline("text-generation", model="zzzmahesh/granite-4.1-3b-weight-edited")で読み込むか、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedで読み込み、chat templateを適用してgenerateする。vLLMではpipでvllmを導入し、vllm serve "zzzmahesh/granite-4.1-3b-weight-edited"を実行する例がある。

## 変更履歴

- 2026-12-27: 初回登録
