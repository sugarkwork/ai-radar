---
name: "Anti-Slop"
genre: "coding-agent"
url: "https://github.com/RealMrHex/anti-slop"
repo: "RealMrHex/anti-slop"
license: "MIT"
stars: 4
language: "HTML"
created: "2026-11-11"
updated: "2026-11-11"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 3238
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく登録。Claude Code以外のAgent Skills対応クライアントは標準形式として動作が期待されるが、個別の動作確認は未実施。Skills CLI経由の導入もメンテナー未検証。効果の独立評価は確認できていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:10:18.566269+00:00"
---

# Anti-Slop

## 出来ること

- READMEによると、Anti-SlopはUI向けのAgent Skillで、既存の汎用的なUIパターンを見分け、製品・利用者・タスクに応じたデザイン判断を支援する。`create` は新規UIの作成、`refine` は既存UIの対象を絞った改善、`audit` はコードを変更せず問題を報告するワークフロー。監査結果には場所、分類、深刻度、確信度、根拠の種別、具体的な提案などを含めると説明されている。これらはREADME上の機能説明であり、独立した効果検証は確認していない。

## 目的・背景

- READMEでは、特定のスタイルを一律に押し付けず、プロダクトや利用者、タスクに沿ったUI判断を促すことを目的としている。アクセシビリティ要件や既存のデザインシステム、機能・実コンテンツ・ブランドを保つ方針も示されている。

## 依存関係

- READMEには実行時依存関係、CLI、ブラウザー自動化がないと記載されている。エージェントが自身のツールでプロジェクトを読み書きし、Anti-SlopはMarkdownの指示と参照資料を提供する。

## 実行条件

- Agent Skills形式に対応するコーディングエージェントで利用する。READMEはClaude Codeの形式と導入パスをドキュメント照合済みとし、他の対応クライアントについては標準形式として動作が期待されるが個別未検証と記載。手動導入ではSkillディレクトリをエージェントのSkills用ディレクトリへ配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動導入例は `git clone https://github.com/RealMrHex/anti-slop ~/.claude/skills/anti-slop`。プロジェクト単位なら `.claude/skills/anti-slop` に配置する。他のエージェントではそれぞれのSkillsディレクトリを確認する。導入後は `/anti-slop create ...`、`/anti-slop refine ...`、`/anti-slop audit ...` のように依頼する。スラッシュコマンドがない環境では自然文で利用を依頼する。

## 変更履歴

- 2026-12-26: 初回登録
