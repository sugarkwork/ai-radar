---
name: "Deep Research Skills"
genre: "coding-agent"
url: "https://github.com/Weizhena/Deep-Research-skills"
repo: "Weizhena/Deep-Research-skills"
license: "MIT"
stars: 2786
language: "Python"
created: "2025-12-29"
updated: "2026-08-23"
forks: 225
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6956
archived: false
flags: ["unverified"]
risk_notes: "READMEに日本語対応の明記はなく、日本語での利用可否は不明。対応するOSや各ツールの最低バージョンもREADMEでは特定されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137180448304382003"]
fetched_at: "2026-12-27T19:22:08.745387+00:00"
---

# Deep Research Skills

## 出来ること

- 調査項目と収集フィールドを含むアウトラインを作り、項目ごとの深掘り調査を行い、結果からMarkdownレポートを生成するワークフロー。READMEには、深掘り調査で並列エージェントを使う説明がある。

## 目的・背景

- READMEは、調査の各段階で人が確認・制御できる二段階の調査ワークフローとして説明している。

## 依存関係

- READMEのClaude Code、OpenCode、Codexそれぞれの導入手順に、Python依存関係としてPyYAMLのインストールが記載されている。OpenCodeではウェブ検索にExaを有効化する設定も記載されている。

## 実行条件

- READMEにはClaude Code、OpenCode、Codex向けの導入手順がある。Codexではマルチエージェント機能を有効にする設定例が掲載されている。OSや各ツールの最低バージョンはREADMEに明記されていない。

対応言語: READMEには英語版と中国語版のskillディレクトリが記載されている。調査対象として入力できる自然言語の対応範囲は明記されていない。（出典: https://github.com/Weizhena/Deep-Research-skills）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、利用するエージェント環境向けのskillファイルとweb researcher/search agent関連ファイルを配置する。READMEに従ってPyYAMLを導入し、Codexでは設定ファイルにエージェント設定を追加する。`/research`でアウトラインを作成し、`/research-deep`で調査、`/research-report`でMarkdownレポートを生成する。

## 変更履歴

- 2026-12-27: 初回登録
