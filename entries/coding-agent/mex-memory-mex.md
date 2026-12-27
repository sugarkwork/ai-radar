---
name: "MEX"
genre: "coding-agent"
url: "https://github.com/mex-memory/mex"
repo: "mex-memory/mex"
license: "MIT"
stars: 1821
language: "TypeScript"
created: "2026-03-21"
updated: "2026-12-23"
forks: 153
open_issues: 53
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 68292
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2132075495881900451"]
fetched_at: "2026-12-27T00:54:35.538562+00:00"
---

# MEX

## 出来ること

- 保存したプロジェクトのルールやレビュー由来のガイダンスを、根拠と現在のコードに照らして確認し、Claude CodeやCodexのセッション開始時・プロンプト時・ツール使用時などに提示する。コードの呼び出し元を調べる `mex graph callers` や、古くなったガイダンスを確認する `mex check` もREADMEに記載されている。

## 目的・背景

- チームのレビューで繰り返し指摘される規約やプロジェクト固有の手順を、コーディングエージェントが参照できる形で保持し、コード変更後も根拠が有効か確認するためのプロジェクトメモリ。

## 依存関係

- READMEはNode.js 22.17以降を要求。Deep Analysisの利用にはエージェントのプランが使われる場合があり、GitHubレビューの取り込みには `gh auth login` が必要と記載されている。

## 実行条件

- macOS、Linux、Windowsに対応。npmで `mex-agent` をグローバルインストールし、対象リポジトリで `mex` を実行してセットアップする。READMEはClaude CodeまたはCodexが必要としており、Codexではフックを一度承認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.17以降の環境で `npm install -g mex-agent` を実行。2. 対象リポジトリに移動して `mex` を起動し、ローカルダッシュボードでプロジェクトを選んでセットアップ。3. 例として `mex note "Run npm run test:unit before pushing"` でメモを追加し、`mex check` で確認、`mex brief --agent claude-code` でエージェント向けの内容を表示する。

## 変更履歴

- 2026-12-27: 初回登録
