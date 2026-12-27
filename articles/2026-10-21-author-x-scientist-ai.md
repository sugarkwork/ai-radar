---
name: "X-Scientist: 創薬向け再帰的自己改善エージェントAIプラットフォーム"
genre: "agent-framework"
url: "https://www.xaira.com/news/x-scientist-recursive-self-improving-agentic-ai-platform"
published: "2026-10-21"
flags: ["unverified"]
risk_notes: "評価値や実験結果はXairaによる報告で、この記事とは別の独立検証は確認していない。一般利用者が再現できる公開実装・データ・詳細手順も記事からは確認できず、実用性と再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:25:00.689625+00:00"
---

# X-Scientist: 創薬向け再帰的自己改善エージェントAIプラットフォーム

## テーマ

- Xaira Therapeuticsが紹介する、創薬研究向けのエージェントAI基盤X-Scientist。科学的な問いの調査、計算ワークフローの実行、結果の評価と次の調査計画の更新を扱う。

## 著者の主張

- Xairaは、リードエージェントが調査を計画・分担・評価し、ワーカーエージェントがデータやツールを使って作業する構成を説明している。動的タスクグラフで計画と依存関係を更新し、明示した評価基準で候補結果を検証するという。公開ベンチマークでは比較対象のハーネスを上回ったと報告。また、肝細胞のPerturb-seq実験では、TGF-β応答を戻す遺伝子摂動候補のヒット率がX-Scientist候補7.1%、人手選定6.9%、ランダム選定0.9%だったと記載している。自律研究の試験ではPerturbQAで最高のbest-so-far validation AUROC 0.6789、推定API費用30.52ドルを報告している。これらは記事著者の報告値。

## 裏取り・注意点

- 公式記事には構成、評価設定、実験系、比較値が記載されているため、記事そのものを手順・技術情報の出典として扱う。ベンチマークと細胞実験の数値はXairaの報告であり、独立実測とは区別する。一般向けの実装、使用手順一式、再現用データの公開はこの記事から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Xaira Therapeutics公式記事「X-Scientist: A Recursive Self-Improving Agentic AI Platform for Drug Discovery」。公開日: 2026-10-21。

## 変更履歴

- 2026-12-27: 初回登録
