---
name: "Skills Janitor"
genre: "coding-agent"
url: "https://github.com/khendzel/skills-janitor"
repo: "khendzel/skills-janitor"
license: "MIT"
stars: 167
language: "Shell"
created: "2026-03-23"
updated: "2026-09-30"
forks: 24
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 2304
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は必要なものをbashとpython3のみとするが、公式READMEはcurlもRequirementsに列挙している。 元投稿は依存関係をbashとpython3のみとしていますが、公式READMEのRequirementsにはcurlも記載されています。READMEは2026年9月時点でmaintenance modeとし、Claude Codeでは一部機能がネイティブ対応済みと説明しています。投稿中の178件を調べて2件をリスク判定したという結果は投稿者の報告で、独立検証は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2135004616467386622"]
fetched_at: "2026-12-22T07:42:48.564575+00:00"
---

# Skills Janitor

## 出来ること

- 公式READMEによると、Skills JanitorはClaude CodeとOpenAI Codex向けのツールで、Skillの棚卸し・重複検出・利用状況の表示、MCPサーバーの利用状況確認、セキュリティ上の疑わしいパターンのヒューリスティック検査を提供します。`/janitor-swipe`ではSkillとMCPサーバーを利用状況などに基づいて並べ、削除・維持・スキップを選べます。削除対象の適用は確認操作を経て行い、MCP設定の削除では`.bak`バックアップを作成すると説明されています。セキュリティ判定はREADME自身がヒューリスティックと説明し、RISKはマルウェア判定ではなく確認を促すものとしています。

## 目的・背景

- READMEでは、SkillやMCPの利用状況とコンテキスト負荷を確認し、未使用項目や重複、壊れたリンクなどを整理する用途を説明しています。README記載では2026年9月時点でmaintenance modeで、Claude Codeに一部の同等機能が追加されたため、新機能の予定はないとしています。

## 依存関係

- 公式READMEのRequirementsはBash、Python 3、curlです。pipやNode.jsモジュールのインストールは不要と記載されています。したがって、元投稿の「bashとpython3のみ」という依存関係の説明とはcurlの有無が食い違います。

## 実行条件

- READMEはClaude CodeとOpenAI Codexに対応すると記載しています。スワイプ画面の実行例は`!bash ~/.claude/skills/skills-janitor/scripts/swipe.sh`で、`!`によりClaude CodeのBashツールではなく実端末で実行する必要があると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code導入例は`/plugin marketplace add khendzel/skills-janitor`、続けて`/plugin install skills-janitor`です。SkillとMCPの対話的な整理は、導入後に`!bash ~/.claude/skills/skills-janitor/scripts/swipe.sh`を実端末で実行します。操作は←削除、→維持、↓スキップ、`u`取り消し、`i`詳細表示、`q`終了です。

## 変更履歴

- 2026-12-22: 初回登録
