---
name: "Contains Studio AI Agents"
genre: "coding-agent"
url: "https://github.com/contains-studio/agents"
repo: "contains-studio/agents"
license: "unknown"
stars: 12426
language: "unknown"
created: "2025-07-28"
updated: "2025-07-28"
forks: 2465
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 143
archived: false
flags: ["unverified"]
risk_notes: "READMEは「fully functional and tested」と記載するが、独立した動作確認は未実施。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/thegreatest_sv/status/2123778647962059253"]
fetched_at: "2026-12-26T03:18:18.314853+00:00"
---

# Contains Studio AI Agents

## 出来ること

- READMEによると、設計、エンジニアリング、マーケティング、プロダクト、運用、テストなどの役割別エージェント定義をClaude Codeで利用できる。タスクを説明して適切なエージェントを呼び出すほか、名前を指定して依頼する利用例が示されている。

## 目的・背景

- 急速な開発の各工程を支援する専門エージェントのコレクションとして公開されている。READMEは、複数エージェントの連携や具体的なタスク指示をベストプラクティスとして挙げる。

## 依存関係

- README記載の利用先はClaude Code。個別エージェントが利用するツールは各エージェント定義に記載されると説明されているが、依存パッケージの一覧はREADMEにない。

## 実行条件

- READMEの手順はリポジトリをcloneし、エージェントファイルを `~/.claude/agents/` にコピーしてClaude Codeを再起動するもの。READMEに示された手順と利用条件であり、実機での動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドでcloneし、`cp -r agents/* ~/.claude/agents/` を実行してからClaude Codeを再起動する。起動後、タスクを説明するかエージェント名を指定して依頼する。

## 変更履歴

- 2026-12-26: 初回登録
