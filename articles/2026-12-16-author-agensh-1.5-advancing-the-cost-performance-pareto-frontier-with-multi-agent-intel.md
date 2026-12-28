---
name: "Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence"
genre: "article"
url: "https://arxiv.org/abs/2612.26966"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "投稿の「16エージェントで4時間」は一次資料と一致しない。著者ページでは16エージェントの実行時間は6時間で、73.0%・1タスク平均1,472ドルは6時間時点の値。実験結果は著者らの報告であり、独立再現は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TiagerBao/status/2137477593842733262"]
fetched_at: "2026-12-28T11:45:17.888939+00:00"
---

# Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence

## テーマ

- Agensh 1.5は、中央の司令役を置かず、複数のコーディングエージェントが共有ワークスペース・メッセージ機構・共有コンテキストを使って作業を分担するハーネス。記事は、エージェントが作業完了や引き継ぎ後にセッションを終了し、新しいコンテキストのエージェントが組織の共有状態から作業を続けるライフサイクル変更と、担当外の作業への提案機構を説明する。

## 著者の主張

- 著者らは、最難関ProgramBench 5課題でClaude Opus 5.5（Claude Codeハーネス）とGPT 6.1 Sol（Codexハーネス）を評価し、単一エージェント96時間または16エージェント6時間の各チェックポイントを比較したと報告。Claude Opus 5.5の16エージェント構成は6時間時点で平均テスト通過率73.0%、タスク当たり平均費用1,472ドル。DeepSWEの最難関20課題ではClaude Opus 5.5で1.5時間・3シード平均とし、8エージェント時の通過率をAgensh 1.5で43.3%、1.0で33.3%と報告している。これらは著者らが示した実験結果であり、独立実測ではない。

## 裏取り・注意点

- 論文ページでタイトル、著者、2026-12-16の提出日を確認。著者のプロジェクトページで実験設定、数値、ライフサイクル変更、提案機構を確認し、Microsoft公式GitHub READMEでAgensh 1.5、対応バックエンド（Copilot、Codex、Claude Code、Pi）、Gitea・Mattermost・共有コンテキストの説明、MITライセンスを照合した。投稿の16エージェント・4時間という説明は、公式資料の16エージェント・6時間と食い違う。記事の評価は著者報告で、ここでは実験を再実行していない。LinuxおよびDocker Compose v2の要件は確認した一次資料の該当箇所で確認できず、未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.26966
著者のプロジェクトページ: https://agens-harness.github.io/project/v1-5/
公式リポジトリREADME: https://github.com/microsoft/Agensh

## 変更履歴

- 2026-12-28: 初回登録
