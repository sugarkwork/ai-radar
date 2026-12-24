---
name: "SpillKV"
genre: "model-serving"
url: "https://github.com/Yingming-Mao/SpillKV"
repo: "Yingming-Mao/SpillKV"
license: "unknown"
stars: 4
language: "unknown"
created: "2026-12-15"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 765
archived: false
flags: ["unverified"]
risk_notes: "READMEは訓練・推論コード、アダプター、ルーター重みを「coming soon」としており、現時点で実行可能な実装一式は確認できません。評価値はREADME記載の著者報告で、独立した再現確認はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133788603084108205"]
fetched_at: "2026-12-24T11:06:58.326287+00:00"
---

# SpillKV

## 出来ること

- READMEでは、ハイブリッドのrecurrent–attention LLMに対し、固定長のGPU上の作業メモリ、連想メモリ、選択的な逐語メモリ、およびホストRAM上の会話履歴検索を組み合わせるSpillKVを説明しています。外部メモリから抜粋を取得して作業メモリに追加する構成です。

## 目的・背景

- 長い文脈をすべてGPU KV cacheに保持するとメモリが文脈長に応じて増えるという課題に対し、情報を外部に保持し必要時に検索することでGPUメモリを抑える設計を提示しています。READMEはQwen3.5-9BとQwen3.6-35B-A3Bを例に挙げています。性能値はREADMEに記載された著者報告です。

## 依存関係

- READMEに記載された依存関係は確認できません。

## 実行条件

- READMEは訓練・推論コード、アダプターとルーター重み、カーネルおよびallocator prototypeを公開予定として記載しています。実行可能なコードの公開状況や具体的な実行条件は、このREADME資料からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに実行手順は記載されていません。現段階では、記載されたメモリ階層と評価内容を技術情報として参照できます。

## 変更履歴

- 2026-12-24: 初回登録
