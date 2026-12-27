---
name: "claude-referee"
genre: "coding-agent"
url: "https://github.com/ismaildasci/claude-referee"
flags: ["unverified"]
risk_notes: "添付READMEが途中で切れているため、依存関係、実行条件、導入手順の詳細は確認できていません。投稿にある費用・処理時間の数値も、確認できたREADME範囲では裏付けられません。README記載の測定結果は著者側の報告で、独立実測ではありません。"
repo: "ismaildasci/claude-referee"
stars: 14
forks: 3
open_issues: 0
size_kb: 13190
language: "TypeScript"
created: "2026-09-30"
updated: "2026-11-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124858162150809692"]
fetched_at: "2026-12-27T13:32:34.919689+00:00"
---

# claude-referee

## 出来ること

- Claude Codeの`done`、`decide`、`judge`、`claims`（旧名`verify`）コマンドからJevへ小さな判断を送り、確率に基づく短い回答を表示します。判定に問題がなければ何も表示せず、見つかった場合は最大300文字の注記を出すとREADMEにあります。セッション開始時にはコマンドの使い方を最大800文字で伝えます。停止時の確認は`shadow`モードで記録し、`soft`モードでは警告を追加します。停止をブロックする`active`モードは計画中で、READMEは現時点で推奨していません。

## 目的・背景

- READMEは、コーディングエージェントの「テストは全部通った」「完了した」といった主張を確認するにはテスト実行などの手間がかかることを背景として説明しています。大きな判断はClaudeに残し、検査可能な小さな判断をJevに渡して記録を残す設計です。README記載の測定は著者によるもので、対象や条件が限られると明記されています。

## 依存関係

- 添付READMEの確認できた範囲では、必要な依存関係を特定できません。

## 実行条件

- Claude Code向けの非公式プラグインで、確認できたREADME範囲では詳細な対応環境や実行条件を特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはInstallへの案内がありますが、添付範囲に導入コマンドは含まれていません。導入後はClaude Code上で`done`、`decide`、`judge`、`claims`の各コマンドを使う構成と説明されています。

## 変更履歴

- 2026-12-27: 初回登録
