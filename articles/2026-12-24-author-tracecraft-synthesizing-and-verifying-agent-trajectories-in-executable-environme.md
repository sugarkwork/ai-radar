---
name: "TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments"
genre: "article"
url: "https://arxiv.org/abs/2612.40269"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "論文中のデータ件数やベンチマーク結果は著者らの報告であり、独立した再現・実用性の確認はしていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138472050243121328"]
fetched_at: "2026-12-31T04:41:25.412783+00:00"
---

# TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments

## テーマ

- 実行可能な環境で、ツールを使うエージェントの複数ターン軌跡を合成し、検証する枠組みTraceCraftを扱う技術報告。

## 著者の主張

- 著者らは、利用可能な能力・ユーザープロファイル・環境プロファイルからシナリオを構成し、初期状態に基づくタスクと成功条件を生成する方法を提示している。適応的なユーザーシミュレーターとエージェントを実環境で対話させ、ルールベース、モデルベース、ポリシーや観測に基づく不変条件の検証を組み合わせる。論文では品質管理後に8,000超の軌跡と90,000超の学習可能なアシスタントターンを得て、Qwen3-4BとQwen3-8Bの教師あり微調整で4つのベンチマークの平均スコアが向上したと報告している。

## 裏取り・注意点

- arXiv掲載の本文には、シナリオ生成、タスク定義と成功仕様、ユーザーシミュレーション、軌跡の品質管理について具体的な構成と検証方法が記載されている。件数と性能は著者らの実験報告で、独立検証や実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと本文（v2）。

## 変更履歴

- 2026-12-31: 初回登録
