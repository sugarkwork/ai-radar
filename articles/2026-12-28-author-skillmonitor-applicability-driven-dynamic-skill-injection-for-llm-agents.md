---
name: "SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents"
genre: "article"
url: "https://arxiv.org/abs/2612.44826"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "性能値は論文著者による報告で、独立した再現・実機での検証は確認していない。評価はQwen3.5-9BおよびDeepSeek-V4-Flashを用い、AppWorld、GAIA、BFCL-V3、τ²-benchで行われたと記載されている。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138255029333373195"]
fetched_at: "2026-12-30T15:51:27.621751+00:00"
---

# SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents

## テーマ

- LLMエージェントが現在の状況や実行予定の操作に合う再利用可能な手順（skill）を、実行時に選んで注入する手法「SkillMonitor」。

## 著者の主張

- 論文では、失敗軌跡から再利用可能なスキルと適用条件を抽出し、合成した適用可否データで0.6Bのcross-encoder monitorを学習させる。実行時はエージェントが操作を提案した後、monitorが候補スキルを評価し、候補がある場合にLLM judgeが適用条件を確認する。採用されたスキルは一時的なヒントとして同じエージェントに渡され、操作を修正してから実行する。著者は、Qwen3.5-9Bで動的なexperience-injection baselineと比較し、平均タスク完了率が4.70ポイント向上、トークン使用量が22〜35%減少、実行時間が48〜59%短縮したと報告している。

## 裏取り・注意点

- 手法、実行時の処理順序、評価条件、数値はarXiv掲載の論文本文で確認。これは論文著者による実験結果の報告であり、独立検証済みの性能値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.44826

## 変更履歴

- 2026-12-30: 初回登録
