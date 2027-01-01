---
name: "MERNIK"
genre: "eval"
url: "https://github.com/wepiqx/MERNIK"
repo: "wepiqx/MERNIK"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-09-21"
updated: "2027-01-01"
forks: 0
open_issues: 1
commits_30d: 70
commit_cadence: "daily"
commits_90d: 100
size_kb: 18143
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137883363427934680"]
fetched_at: "2027-01-01T08:44:42.620570+00:00"
---

# MERNIK

## 出来ること

- GGUFモデルの量子化で、サイズ予算に応じてテンソルごとの精度を割り当てます。READMEには、`imatrix`によるスコアリング、複数の割り当て方式、テンソル保護、dry-run、意図したテンソル型と実際の出力の照合、任意の評価・検証機能が記載されています。

## 目的・背景

- READMEによると、llama.cppの標準量子化が組み込みのテンソル型混合を使うのに対し、本ツールはチェックポイントとキャリブレーションに基づき、指定サイズ内でテンソルごとの精度を割り当てることを目指しています。READMEはモデルや評価指標によって結果が異なり、すべてのモデルで全ベースラインに勝つことは保証しないとしています。

## 依存関係

- Pythonパッケージは`requirements.txt`から導入します。必須importとして`gguf`、`numpy`、`safetensors`、`ml_dtypes`が記載されています。外部ツールとして`llama-quantize`が常に必要で、評価・検証には`llama-perplexity`と`llama-server`を使います。

## 実行条件

- Python 3.10以上が必要で、開発・テスト環境は3.12〜3.14とREADMEに記載されています。入力には通常BF16またはF16のソースチェックポイントと、llama.cppの`llama-imatrix`で作成した`.imatrix.gguf`を使います。`llama-quantize`はPATH、`LLAMA_QUANTIZE`、または`--llama.cpp`で指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/wepiqx/MERNIK.git`して`cd MERNIK`。2. `pip install -r requirements.txt`。3. `python main.py --model M.gguf --imatrix M.imatrix.gguf --size 6800`で割り当てとllama.cpp dry-runを行う。4. 出力を作る場合は`--output M-MERNIK.gguf --run`を加えて実行します。

## 変更履歴

- 2027-01-01: 初回登録
