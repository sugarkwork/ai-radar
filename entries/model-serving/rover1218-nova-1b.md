---
name: "Nova-1B"
genre: "model-serving"
url: "https://github.com/Rover1218/nova-1b"
repo: "Rover1218/nova-1b"
license: "Apache-2.0"
stars: 35
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 4
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1839
archived: false
flags: ["unverified"]
risk_notes: "READMEはNovaを大規模モデルの代替ではない学習プロジェクトと説明し、事実や数学の誤り、長いコード等の弱点を挙げています。掲載スコアはリポジトリ独自の評価コードによるもので、評価データや質問の限界もREADMEに記載されています。モデルの日本語対応、重みの利用条件、実行時の資源要件の詳細は、提示されたREADMEの範囲では確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136687930077008347"]
fetched_at: "2026-12-26T14:57:40.358076+00:00"
---

# Nova-1B

## 出来ること

- 約9.7億パラメータのコード・英語チャットモデルNovaの学習パイプライン、ノートブック、評価コードと学習の記録を参照できます。READMEにはHugging Face Transformersでモデルを読み込み、チャット形式で推論する例があります。

## 目的・背景

- 作者は、大規模なGPUクラスターがなくてもLLMの構築を学べることを示す学習プロジェクトとして説明しています。READMEでは、モデルは大規模モデルの代替ではなく、事実や数学を誤ることが多いとしています。

## 依存関係

- READMEのローカル実行例は `transformers>=4.56`、`accelerate`、`torch` をインストールします。学習にはJAXを使用したと記載されています。

## 実行条件

- ローカル推論はPython 3.10以上が必要で、GPUがあると有利、CPUでも動くが遅いとREADMEに記載されています。モデルの入力を含む最大コンテキスト長は4,096トークンです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`pip install "transformers>=4.56" accelerate torch` を実行し、`Anindya121/Llama-Nova-1B-Chat` を `AutoTokenizer` と `AutoModelForCausalLM` で読み込みます。メッセージをチャットテンプレートに通し、`model.generate` で出力を生成します。

## 変更履歴

- 2026-12-26: 初回登録
