---
name: "Claude AI Music Skills"
genre: "agent-framework"
url: "https://github.com/bitwize-music-studio/claude-ai-music-skills"
repo: "bitwize-music-studio/claude-ai-music-skills"
license: "CC0-1.0"
stars: 687
language: "Python"
created: "2026-01-14"
updated: "2026-11-21"
forks: 153
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12797
archived: false
flags: ["unverified"]
risk_notes: "Suno MCPを使う生成はプランのクレジットを消費し、ビジュアル機能には有料プランが必要とREADMEに記載。Codex対応は実験的で、多くのスキルがClaude Codeを前提とする。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119456820758524021"]
fetched_at: "2026-11-22T13:34:05.781892+00:00"
---

# Claude AI Music Skills

> 出典の確認日時: 2026-11-22 13:33 UTC ～ 2026-11-22 13:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeの会話からアルバム制作を進めるプラグイン。READMEでは、コンセプト作成、歌詞、Suno向けプロンプト、音声マスタリング、リリース準備を説明している。研究を伴う制作では、専門別のサブエージェントが資料を集め、主張を照合し、人の確認後に歌詞生成へ進む。80以上のMCPツールを備え、歌詞分析、音声処理、状態管理などを扱う。

## 目的・背景

- 作者は、楽器を学ばなかった自身の音楽制作をAIで支援するプロジェクトとして始め、Claude Codeのプラグイン構成、エージェント型ワークフロー、複数モデルの連携、MCPツールを深く活用することも目的として説明している。

## 依存関係

- Claude Codeプラグインとして利用する。MCPサーバーと音声ツールにはPython 3.11以上が必要。Suno MCPサーバーは任意で、利用しない場合も歌詞とスタイルプロンプトをSunoのサイトへ貼り付けて進められる。

## 実行条件

- READMEではmacOS、Linux、WSL2、ネイティブWindowsをサポート対象としている。iTerm2を使うリスニング表示はmacOSが必要。Codexからも導入できるが実験的対応で、セットアップ手順はClaude Codeを前提としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add bitwize-music-studio/claude-ai-music-skills`、続けて `/plugin install bitwize-music@bitwize-music` を実行し、`/bitwize-music:setup` で環境設定、`/bitwize-music:configure` でアーティスト名と作業場所を設定する。

## 変更履歴

- 2026-12-05: 初回登録
