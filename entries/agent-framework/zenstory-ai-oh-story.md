---
name: "Oh Story"
genre: "agent-framework"
url: "https://github.com/zenstory-ai/oh-story"
repo: "zenstory-ai/oh-story"
license: "MIT"
flags: ["unverified"]
risk_notes: "README に示された実行例や機能の実用性・再現性は独立に確認していません。"
stars: 9680
forks: 1344
open_issues: 3
size_kb: 18770
language: "JavaScript"
created: "2026-04-22"
updated: "2026-12-22"
archived: false
commits_30d: 36
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:31:33.113920+00:00"
---

# Oh Story

## 出来ること

- 公式 README は、長編・短編小説の執筆向けに、題材調査、作品分析、構成・本文執筆、文章の修正、表紙画像生成などを扱う14個の skill を案内しています。ファイルシステムに設定・大綱・本文・追跡情報を保存する設計や、複数のプログラミング Agent への対応も説明されています。機能説明は README の記載です。

## 目的・背景

- 小説執筆の工程を Agent 用 skill としてまとめ、設定や伏線などの情報をファイルに記録して執筆を続けやすくすることを目的とする、と README は説明しています。README の実行例・効果説明は作者側の報告であり、独立検証済みの性能評価ではありません。

## 依存関係

- README によると、コアのチェック機能と5環境向け hooks は依存パッケージのない Node.js 18 以降を使用します。長編分析で人物関係図を任意生成する場合は Python 3 が必要です。

## 実行条件

- README は Claude Code、Codex CLI、Google Antigravity、OpenCode、ZCode、OpenClaw、Reasonix の7環境を挙げています。子 Agent と hooks を使える機能は `/story-setup`（Codex は `$story-setup`）で配置し、その後に新しいセッションを開始する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README 記載のインストール例は `npx skills add zenstory-ai/oh-story -y -g` です。`-g` を外すと現在のディレクトリへのインストールになります。インストール後、執筆プロジェクトのルートで `/story-setup` を実行（Codex は `$story-setup`）し、新しいセッションを開始します。

## 変更履歴

- 2026-12-22: 初回登録
