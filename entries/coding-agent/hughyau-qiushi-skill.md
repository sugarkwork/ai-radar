---
name: "求是 Skill"
genre: "coding-agent"
url: "https://github.com/HughYau/qiushi-skill"
repo: "HughYau/qiushi-skill"
license: "MIT"
stars: 4003
language: "JavaScript"
created: "2026-03-25"
updated: "2026-12-04"
forks: 301
open_issues: 21
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 3889
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2123027045852885320"]
fetched_at: "2026-12-24T02:04:39.672797+00:00"
---

# 求是 Skill

## 出来ること

- 公式READMEでは、実事求是を総原則に、矛盾分析・実践認識論・調査研究など9つの方法論をAI Agent Skillsとして提供すると説明している。各skillには操作規程や出力テンプレート等があり、複数のskillを組み合わせるworkflowsも用意されている。これは作者による機能説明で、効果の独立検証を示すものではない。

## 目的・背景

- 複雑な問題で主要な論点を見失う、調査前に結論を出す、成果を点検しないといったAI Agentの課題に対し、方法論を実行可能な認知ツールとしてまとめたものとREADMEは説明している。

## 依存関係

- README記載のCLIインストール手順ではNode.jsとnpxを使う。Node.jsがない場合は、skills/以下のディレクトリをホストのskillsディレクトリへコピーする方法も案内されている。

## 実行条件

- READMEでは、npxによる対話式インストール、または--targetと--scopeを指定したインストールを案内。Claude Code Marketplace経由の導入方法と、Markdown slash commands対応助手でのコマンド利用方法も記載されている。個々のホストや環境での動作はここでは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsがある環境では、リポジトリの案内に従い `npx qiushi-skill` を実行して対話式に導入する。対象とスコープを指定する場合の例は `npx qiushi-skill install --target claude-code --scope user`。導入後の確認コマンドとして `npx qiushi-skill validate` が記載されている。

## 変更履歴

- 2026-12-24: 初回登録
