---
name: "Gavel-1 Nano"
genre: "eval"
url: "https://huggingface.co/grafanalabs/gavel-1-nano"
model: "grafanalabs/gavel-1-nano"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Grafana JudgeBenchは非公開の合成セッションによるGrafana Labs内の評価で、公式記載では不良セッション354件中161件（45%）をpass判定した。実利用データでの性能は未確認で、合否ゲートではなく確認対象の仕分けに使うよう案内されている。"
downloads: 317
likes: 10
created: "2026-11-25"
updated: "2026-12-18"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2131895387321725357"]
fetched_at: "2026-12-27T08:23:12Z"
---

# Gavel-1 Nano

## 出来ること

- 記録済みのエージェントセッション（ユーザー依頼、エージェントの発言、ツール呼び出しと結果）を読み、依頼どおりに作業したかをfail・partial・passそれぞれの確率で採点する。文章生成やツール実行、セッション外の事実確認は行わず、記録された証拠を判定する。

## 目的・背景

- Grafana Labsは、大量のエージェントセッションを仕分けし、人またはより大きな判定モデルが確認する対象を選ぶ用途を案内している。同社の非公開Grafana JudgeBenchテストでスコア37.7。不良セッション354件中161件（45%）をpass判定したと報告しており、単独の合否ゲートとして使わないよう明記している。

## 収録ファイル

- BF16のモデル重みと、Transformersから読み込むためのd3-nanoランタイムファイルを含む。モデルカードはmodeling_d3.py、d3_runtime.pyおよびそれらがimportするファイルを挙げている。

## 実行条件

- 公式モデルカード記載の条件はPython 3.12以降、CUDA GPU、VRAM 12 GB。BF16で32,768トークンのセッションを処理する場合、GPUメモリは約8.3 GiBとの記載。Transformersのtrust_remote_code=Trueでリポジトリ内コードを実行する方式で、READMEはコード確認後にrevisionを固定するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例ではpip install -r requirements.txtの後、transformersのAutoModel.from_pretrained("grafanalabs/gavel-1-nano", trust_remote_code=True)でロードし、system_oneにstateとquestionsを渡す。outcomeのprobabilitiesからpass確率を取り出す。例の0.5閾値は公式モデルカードの判定例であり、自分のラベル付きデータで閾値を選ぶよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
