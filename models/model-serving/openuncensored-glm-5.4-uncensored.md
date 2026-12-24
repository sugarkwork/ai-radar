---
name: "OpenUncensored/GLM-5.4-Uncensored"
genre: "model-serving"
url: "https://huggingface.co/OpenUncensored/GLM-5.4-Uncensored"
model: "OpenUncensored/GLM-5.4-Uncensored"
license: "other"
flags: ["unverified"]
risk_notes: "拒否率・回答数・MMLUなどの比較結果は配布者が記載した測定値で、独立検証は確認できていません。作者の記載では重みは780 GBで、掲載された実行例は4基のB300 GPUを使用しています。手元の環境での実用性・再現性は未確認です。"
downloads: 0
likes: 64
created: "2026-12-23"
updated: "2026-12-23"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OpenUncensored/status/2135763223638868262"]
fetched_at: "2026-12-24T10:07:43.117076+00:00"
---

# OpenUncensored/GLM-5.4-Uncensored

## 出来ること

- 配布者の説明では、GLM-5.4の重みの一部にrank-4の変更を加えたモデルです。Hugging FaceのモデルカードにはTransformers、vLLM、SGLangを使ったテキスト生成とサーバー起動の例があります。作者は96件の有害な依頼を使った比較結果も掲載していますが、これは作者報告であり独立検証ではありません。

## 目的・背景

- 配布者は、GLM-5.4の拒否応答を減らす目的で変更したと説明しています。説明によれば、29個のテンソルを変更し、その他のテンソルは元のZ.aiのファイルと同一です。変更方法と比較条件はモデルカードの「How it was made」「Results」に記載されています。

## 収録ファイル

- 配布物は元モデルと同じMXFP8形式・規模と説明され、作者の記載では780 GBです。編集差分を再適用・調査するためのP・Q値を含むedit.safetensorsも説明されています。実際に取得したファイル一覧や内容は確認していません。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLang、Docker Model Runnerの利用例があります。作者の比較実行例はvLLMと4基のB300 GPUを使用しています。ローカル環境で必要となるGPUメモリ、全対応環境での動作、日本語の入出力対応はこの確認では確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのvLLM例では、`pip install vllm`の後に`vllm serve "OpenUncensored/GLM-5.4-Uncensored"`を実行し、`http://localhost:8000/v1/chat/completions`へOpenAI互換形式でリクエストします。SGLangの起動例も同ページにあります。コマンドは掲載内容の確認であり、実行検証はしていません。

## 変更履歴

- 2026-12-24: 初回登録
