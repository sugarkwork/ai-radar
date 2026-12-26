---
name: "harness-profiler"
genre: "coding-agent"
url: "https://github.com/afurmanov/harness-profiler"
repo: "afurmanov/harness-profiler"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿抜粋は本リポジトリの説明に到達する前に途切れており、投稿者が本リポジトリについて何を主張したかは確認できない。READMEではCodexは未対応と明記されている。"
stars: 44
forks: 4
open_issues: 2
size_kb: 5821
language: "HTML"
created: "2026-11-15"
updated: "2026-12-15"
archived: false
commits_30d: 1
commits_90d: 13
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124103072334922005"]
fetched_at: "2026-12-26T12:19:02.562089+00:00"
---

# harness-profiler

## 出来ること

- Claude Code自身がhooks経由で報告する情報を記録し、ツール呼び出しのコールツリー、所要時間、トークン量をテキストまたはHTMLで表示する。セッション単位に加え、ブランチに記録されたセッションの集計も表示できる。READMEはCodexを未対応としている。

## 目的・背景

- skills、subagents、memory filesを組み合わせたClaude Code環境で、期待どおりに動かない、時間がかかる、トークンを消費する、といった状況をトレースから調べるためのツールとして説明されている。READMEの説明は作者による機能説明であり、独立した性能評価ではない。

## 依存関係

- README記載の必要条件はNode.js 18以上とgit。

## 実行条件

- Claude Codeのローカル利用ではプラグインを追加・インストールして利用する。Claude CodeのWebセッションでは、リポジトリにhookを配置する手順が記載されている。Node.jsがない場合、hookは何もせず、doctorコマンドがその状態を報告するとREADMEにある。Codexは未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのローカル環境で、Claude Code内から `/plugin marketplace add afurmanov/harness-profiler`、続けて `/plugin install harness-profiler@harness-profiler` を実行し、`/reload-plugins` または新しいセッションを開始する。セッションの表示には `/show-profile` を使う。コマンドラインでは対象リポジトリから `npx -y github:afurmanov/harness-profiler doctor` で設定状態を確認し、`npx -y github:afurmanov/harness-profiler tree` で最新セッションを表示する。

## 変更履歴

- 2026-12-26: 初回登録
