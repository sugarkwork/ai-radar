---
name: "Claude Code Infrastructure Showcase"
genre: "coding-agent"
url: "https://github.com/diet103/claude-code-infrastructure-showcase"
repo: "diet103/claude-code-infrastructure-showcase"
license: "MIT"
stars: 10063
language: "TypeScript"
created: "2025-10-30"
updated: "2026-07-13"
forks: 1188
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 264
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:36:39.124910+00:00"
---

# Claude Code Infrastructure Showcase

## 出来ること

- READMEでは、hooksによるskillsの自動提案、500行ルールと段階的開示を使うskills構成、専門agent、コンテキストリセット後も使える開発ドキュメントの例を紹介している。README自身は動作アプリではなく、必要な構成をプロジェクトへコピーするリファレンスライブラリと説明している。

## 目的・背景

- 作者は、skillsを手動で呼び出し忘れる問題に対し、UserPromptSubmit hookでプロンプトやファイルの文脈を調べて関連skillを提案する構成を提示している。READMEは作者の実プロジェクトでの利用経験を背景として述べているが、その効果は独立に確認されていない。

## 依存関係

- README記載の要件はNode.js 18以上（20以上を推奨）、npm、jq（任意のStop hooksを有効にする場合のみ）。hooksはbashスクリプトを使う。AI分類を有効にする場合は選択したproviderに応じたAPIキーが必要とされ、Ollamaはローカル利用でキー不要と記載されている。

## 実行条件

- READMEではmacOS、Linux、またはWSL2を対象としている。hooksはbashスクリプトのため、通常のcmd/PowerShellでは動作しないと記載。既定の分類モードはregex/keyword方式で、README上はオフライン・API呼び出しなし。AI分類は任意設定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のセットアップ例：1) `git clone https://github.com/diet103/claude-code-infrastructure-showcase.git`、2) リポジトリ内で `npx tsx setup.ts ~/my-project` を実行。手動の場合は対象プロジェクトへ `.claude/` をコピーし、`.claude/hooks` で `npm install && chmod +x *.sh` を実行する。READMEは導入後の確認方法として `bash .claude/scripts/verify-setup.sh` も案内している。

## 変更履歴

- 2026-12-25: 初回登録
