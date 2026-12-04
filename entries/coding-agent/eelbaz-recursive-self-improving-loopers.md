---
name: "Recursive Self-Improving Loopers (rse_looper)"
genre: "coding-agent"
url: "https://github.com/eelbaz/Recursive-Self-Improving-Loopers"
repo: "eelbaz/Recursive-Self-Improving-Loopers"
license: "unknown"
stars: 250
language: "Python"
created: "2026-11-25"
updated: "2026-11-27"
forks: 23
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1107
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値と実行時間は作者報告で、第三者による独立再現は未実施です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2126205331336540188"]
fetched_at: "2026-11-27T12:16:04.415892+00:00"
---

# Recursive Self-Improving Loopers (rse_looper)

## 出来ること

- READMEによると、`rse_looper`は `thinkingmachines/Inkling-2-Mini` の反復ループ動作を編集するローカル向け手順・ツールです。第1段階の`FP-Solve`は48個のラベルなしプロンプトを用い、168個のBF16/FP32制御・ルーティングテンソルを閉形式で編集すると説明されています。第2段階の`GSPO`は自己検証した生成を使い、隠し問題で更新を評価して採択するとされています。README掲載のベンチマーク数値は作者報告であり、独立検証済みではありません。

## 目的・背景

- READMEは、Inkling-2-Miniのループ深度を既定の3パスから4パスへ変更した際に反復や精度低下が起きるという作者の観測を出発点とし、制御重みの編集で複数パス推論を安定させるレシピとして紹介しています。報告値の対象・評価条件はREADME記載のベンチマーク節を参照してください。

## 依存関係

- READMEのQuick Startでは、モデル読込に`torch`と`transformers`を使い、開発用依存関係を`pip install -e ".[dev]"`で導入すると記載されています。ドライランはTF32、`causal_conv1d`、設定を事前確認するとREADMEにあります。

## 実行条件

- READMEの実行例はPython 3環境とGPUを前提とし、全パイプライン例ではGPU ID `0,1,2,3,4,5`および`--require-causal-conv1d`を指定しています。FP-Solveの所要時間として作者は1 GPUで353秒と報告しています。実際の実行可否や所要時間はここでは検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のドライランは`rse-looper --stage both --dry-run`です。全パイプラインの例は、開発用依存関係を`pip install -e ".[dev]"`で導入した後、`rse-looper --stage both --base-model thinkingmachines/Inkling-2-Mini --gpus 0,1,2,3,4,5 --require-causal-conv1d`を実行します。

## 変更履歴

- 2026-12-04: 初回登録
