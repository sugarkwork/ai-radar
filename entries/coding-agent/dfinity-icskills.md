---
name: "Internet Computer (ICP) Skills"
genre: "coding-agent"
url: "https://github.com/dfinity/icskills"
repo: "dfinity/icskills"
license: "Apache-2.0"
stars: 41
language: "Python"
created: "2026-02-25"
updated: "2026-12-23"
forks: 20
open_issues: 34
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 65
size_kb: 3803
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Under active development」とし、スキル内容はDFINITYエンジニアのレビュー・承認中で変更される可能性があると記載。個々のスキルの実用性やREADME記載の効果は独立検証されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/JarvissRadar/status/2131313242773360699"]
fetched_at: "2026-12-27T19:37:02.483638+00:00"
---

# Internet Computer (ICP) Skills

## 出来ること

- ICP開発向けのエージェント可読なMarkdownスキルを提供する。READMEによると、スキルには通常、ライブラリの前提バージョン、よくある落とし穴、実装コード、ローカルおよびメインネット向けのデプロイ・テスト手順、確認コマンドが含まれる。スキルごとの内容や実行結果は個別に確認が必要。

## 目的・背景

- READMEは、ICP開発でエージェントがcanister IDを誤ったり、非推奨APIを使ったり、重要な注意点を見落としたりする問題への対策として説明している。README上の「Hallucinations prevented」などの効果はプロジェクトの説明であり、独立した評価結果としては確認していない。リポジトリは開発中で、スキル内容はレビュー・承認中と記載されている。

## 依存関係

- スキル本体はプレーンなMarkdownファイルとして提供される。READMEには、スキルの取得・導入方法としてエージェントからのURL取得、`npx skills add dfinity/icskills`、個別ファイルの取得が記載されている。CLI利用時の実行環境や個々のスキル固有の依存関係は対象スキルごとに確認が必要。

## 実行条件

- READMEは、スキル対応エージェントでの利用を案内し、Claude Code、Cursor、Windsurf、Copilotなどを例示している。任意のエージェントでの互換性や各スキルの必要条件は個別に確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法では、対応エージェントに `https://skills.internetcomputer.org/llms.txt` を取得して指示に従わせるか、CLIで `npx skills add dfinity/icskills` を実行する。個別スキルは `https://skills.internetcomputer.org/.well-known/agent-skills/{name}/SKILL.md` から取得できる。

## 変更履歴

- 2026-12-27: 初回登録
