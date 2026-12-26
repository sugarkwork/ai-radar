---
name: "Copilot Fusion: #1 among coding agents, at one-third the cost"
genre: "coding-agent"
url: "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/TiagerBao/status/2132970694246023386"]
fetched_at: "2026-12-26T07:21:41.543234+00:00"
---

# Copilot Fusion: #1 among coding agents, at one-third the cost

## テーマ

- GitHub Copilot Fusionが、コーディングタスクの各ターンでワークフロー、モデル、推論強度を選ぶ仕組みと、GitHubが報告するベンチマーク結果を解説する記事。

## 著者の主張

- GitHubは、Copilot FusionがSingle・Cascade・Critiqueのワークフローを選択し、タスクに応じて複数モデルを使い分けると説明しています。Cascadeでは効率的なモデルの出力を読み取り専用の判定モデルが1〜5で評価し、3以上なら採用、3未満なら強いモデルに修正させるとのことです。Critiqueでは別モデル群の最大3つの批評を受けて原案モデルが修正します。

記事によると、Artificial Analysis Coding Agent Index v2.1でCopilot Fusion Maxは17エージェント中1位、スコア60、タスク当たり$4.13・7.7Mトークン・30分でした。Claude Code with Claude Opus 5.5 (max)はスコア58、$12.61・15.9Mトークン・66分と掲載されています。GitHubはこの比較でFusion Maxの費用が67%低く、トークン数が約半分、所要時間が半分未満だったと述べています。

キャッシュについては、会話のルートモデルを維持する方針や、切り替えコストを考慮して再ルーティングする設計を説明し、同IndexでのFusion Maxのキャッシュヒット率を95%と報告しています。

## 裏取り・注意点

- 技術手順と数値はGitHub公式ブログに掲載された内容を確認したものです。記事はArtificial Analysisの評価を独立評価として紹介していますが、この確認では評価元の個別データや再現実験までは確認していません。記事の注記では、結果は2026年12月4日時点のIndex v2.1で、費用はキャッシュを含むAPI定価を使用し、販促割引とサブスクリプション料金を除外しています。数値は特定の評価条件におけるGitHub記事の報告として扱ってください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub Blog, “Copilot Fusion: #1 among coding agents, at one-third the cost” — https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/

## 変更履歴

- 2026-12-26: 初回登録
