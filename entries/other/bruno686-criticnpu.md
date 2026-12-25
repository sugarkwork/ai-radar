---
name: "CriticNPU"
genre: "other"
url: "https://github.com/bruno686/CriticNPU"
flags: ["unverified"]
risk_notes: "ライセンスと対応OSは添付READMEでは確認できない。性能値は作者報告であり、独立検証は未実施。 GitHub APIでライセンスを確認できていません。"
repo: "bruno686/CriticNPU"
stars: 1
forks: 0
open_issues: 1
size_kb: 929
language: "Python"
created: "2026-03-09"
updated: "2026-11-19"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123476405577040135"]
fetched_at: "2026-12-25T05:11:54.422348+00:00"
---

# CriticNPU

## 出来ること

- LLM推論向けNPUの構成を探索する。Rooflineに基づく決定論的な評価で候補を絞り、演算・HBM・通信のボトルネックを診断する。LLMエージェントが次の構成を提案し、NeuSIMが遅延・電力・メモリ使用量を評価する。prefillとdecodeはそれぞれTTFTとTPOTを指標として別々に最適化する。作者は6 LLM×16配備設定で、最良または同率最良の遅延となった割合をprefill 74%、decode 87.5%と報告している。競合DSE基準手法に対するシミュレータ呼び出し回数は約半分と報告している。

## 目的・背景

- LLM推論のNPU設計では、候補ごとのシミュレーションに要するコストを抑えつつ、ワークロードに応じた構成を探索する必要がある。CriticNPUは演算子単位の需要とハードウェア上限を利用して候補選別と次の設計提案を行う。

## 依存関係

- Conda、Python 3.12、NeuSimの開発用依存関係を使用する。READMEの追加インストール対象はpandas、openai、python-dotenv、matplotlib、scipy、scikit-learn、numpy。LLMエージェント用にOPENAI_API_KEYを設定する。

## 実行条件

- READMEはCondaとPython 3.12を指定する。chip_agent/.envにOPENAI_API_KEYを設定する。実行例はllama3-8b、tp=4、pp=2、bs=16、num-chips=8、power-budget=300、max-hbm-size=80、disaggregated。OSの対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
git clone https://github.com/bruno686/CriticNPU.git
cd CriticNPU
conda create -n neusim python=3.12 -y
conda activate neusim
python -m pip install -e "./NeuSim[dev]"
python -m pip install pandas openai python-dotenv matplotlib scipy scikit-learn numpy
cd chip_agent
cp .env.example .env
```
`.env`に`OPENAI_API_KEY`を設定して実行する。
```bash
python main.py llama3-8b --tp 4 --pp 2 --bs 16 --num-chips 8 --power-budget 300 --max-hbm-size 80 --disaggregated
```

## 変更履歴

- 2026-12-25: 初回登録
