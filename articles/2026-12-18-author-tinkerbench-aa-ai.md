---
name: "TinkerBench-AA：AIエージェントによる小型モデル微調整の評価"
genre: "article"
url: "https://artificialanalysis.ai/evaluations/tinkerbench-aa"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "結果はTinkerBenchの20タスクに対する評価で、Artificial Analysis独自のStirrupハーネスを使用。提供元Thinking Machines自身の結果とは直接比較できず、一般の業務で同じ費用削減や品質向上が得られることは確認されていない。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/TiagerBao/status/2134599031804633360"]
fetched_at: "2026-12-21T01:54:52.764861+00:00"
---

# TinkerBench-AA：AIエージェントによる小型モデル微調整の評価

## テーマ

- TinkerBench-AAは、AIエージェントが用途別タスクに合わせてオープンウェイトの基盤モデルを選び、Tinker APIで微調整し、チェックポイントを提出する能力を評価するベンチマーク。評価対象は品質と推論コストの両方。

## 著者の主張

- Artificial Analysisは、20タスク（公開10、非公開10）で評価し、各モデルを各タスク2回実行したと説明している。エージェントにはタスクごとにTinker利用予算250ドル、最大22時間を設定。Pareto Lift Scoreは、未学習の開始モデル群が覆わない品質・効率領域を、学習済みモデルがどれだけ広げたかを示す。評価記事ではGPT-6.3 Astraが30.5、Claude Fable 5.2が27.2、Gemini 4 Neonが23.4。記事はこれらのベンチマーク結果として報告しており、独立した実測結果と混同しない。

## 裏取り・注意点

- 評価方法の説明では、タスクが学習データと開始モデルを提示し、エージェントが基盤モデル選択、微調整、チェックポイント提出を行い、隠しテストデータで品質と推論コストを採点する。記事中の手順例はベンチマーク環境内の作業例であり、一般環境での再現性や業務上の効果は確認されていない。Artificial Analysisは独自ハーネスを用いるため、Thinking Machinesの評価結果とは直接比較できないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Artificial Analysisの評価ページと方法論、およびベンチマーク提供元Thinking Machinesの公開記事を参照。

## 変更履歴

- 2026-12-21: 初回登録
