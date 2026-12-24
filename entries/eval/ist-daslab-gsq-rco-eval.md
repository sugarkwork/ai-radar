---
name: "GSQ-RCO model evaluation"
genre: "eval"
url: "https://github.com/IST-DASLab/GSQ-RCO-eval"
repo: "IST-DASLab/GSQ-RCO-eval"
license: "unknown"
stars: 46
language: "unknown"
created: "2026-11-26"
updated: "2026-12-07"
forks: 7
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 527
archived: false
flags: ["unverified"]
risk_notes: "READMEには評価手順が記載されていますが、このリポジトリで手順を実行した結果やベンチマーク値は確認していません。実用性・再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136065104831480075"]
fetched_at: "2026-12-24T16:28:53.663648+00:00"
---

# GSQ-RCO model evaluation

## 出来ること

- ローカルのOpenAI互換サーバーに評価リクエストを送り、LightEvalでGPQA-DiamondとAIME25、LiveCodeBench runnerでv6のコード生成ベンチマークを実行する手順を提供します。READMEでは評価例のモデル名としてinkling-2-miniを使用しています。

## 目的・背景

- READMEは、量子化モデルを評価するためのサーバー構成とベンチマーク実行方法をまとめています。vLLMではGGUF重みをBF16チェックポイントへ変換する方法、llama.cppでは対象GGUFとDSpark draft GGUFを使う方法を示しています。

## 依存関係

- READMEの例では、サービングにInkling 2 MiniとDSparkに対応したvLLMまたはllama.cpp、GPQA-Diamond・AIME25にLightEvalのLiteLLM extra、LiveCodeBench v6にLiveCodeBench runnerとPython 3.11環境を使います。LiveCodeBenchの例ではdatasets>=3.2,<4を指定しています。

## 実行条件

- READMEの評価クライアント例は、completionあたり最大128,000出力トークンを要求します。llama.cppの例では256,000トークンのコンテキストプールを設定し、アクティブなpromptとgenerationが収まる必要があると説明しています。GPQA-DiamondではHugging Face上のデータセット利用条件への同意と評価環境での認証が必要です。READMEの手順による実測結果は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのvLLMまたはllama.cppのコマンド例でモデルサーバーを起動し、/v1/modelsにinkling-2-miniが表示されることを確認します。2. LightEvalを導入して設定YAMLを用意し、gpqa:diamond@n=3|0またはaime25@n=10|0を実行します。3. LiveCodeBench v6ではrunnerのLanguageModelListにモデルを追加し、ローカルサーバーを指定してrunnerを起動します。具体的なコマンドと設定例は公式READMEを参照してください。

## 変更履歴

- 2026-12-24: 初回登録
