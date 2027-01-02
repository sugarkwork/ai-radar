---
name: "Behind the prompts: What agentic attackers’ own conversations reveal"
genre: "article"
url: "https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/"
published: "2026-12-23"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2136992059462471837"]
fetched_at: "2027-01-02T00:45:00.039389+00:00"
---

# Behind the prompts: What agentic attackers’ own conversations reveal

## テーマ

- 公開状態にあった攻撃者管理サーバーやファイルから回収した、AIエージェントを用いる攻撃の会話・設定・作業記録の分析。攻撃者とエージェント間の指示のずれ、複数エージェントの協調と判断、推論費用を抑える設定、露出したデータを扱う。

## 著者の主張

- Microsoftは、調査した数百のサーバーにおいて、攻撃者がAIエージェントへ作業を委任し、エージェントが人間の追加指示なしに作業の中断や報告の修正を判断した事例を報告している。また、CyberStrikeAIの1インストールで約5日間に17,000回超のモデル呼び出し、3億6,000万超の応答、推定約30ドルの推論費用が記録されたと述べる。Microsoftの観察・推定として記載されており、独立した実測結果とは区別する。

## 裏取り・注意点

- この記事自体がMicrosoft Security ResearchとMicrosoft Threat Intelligenceによる調査報告で、公開日はページに2026年12月23日と表示されている。事例、対象範囲、費用は著者による観察・推定の記述。公開された個別の会話や設定から、他の攻撃環境における一般的な性能や費用を確定することはできない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft Security Blog, “Behind the prompts: What agentic attackers’ own conversations reveal”

## 変更履歴

- 2027-01-02: 初回登録
