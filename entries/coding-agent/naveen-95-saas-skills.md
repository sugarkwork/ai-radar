---
name: "saas-skills"
genre: "coding-agent"
url: "https://github.com/Naveen-95/saas-skills"
repo: "Naveen-95/saas-skills"
stars: 1
forks: 0
open_issues: 0
size_kb: 125
language: "unknown"
created: "2026-07-16"
updated: "2026-07-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:48:27.627006+00:00"
---

# saas-skills

## 出来ること

- READMEによると、product-blueprintは機能・画面・オンボーディング・設定を設計し、saas-builderは仕様策定から実装・公開準備までを扱う。saas-maintainerは不具合の再現、安全な修正、稼働中のデータ移行を扱う。各スキルは単独でも連携しても利用できる。

## 目的・背景

- SaaS開発の判断や進捗をリポジトリ内のファイルに残し、セッションをまたいで作業を継続するための手順集。作者は認証・決済・データアクセスの検証や変更範囲の管理を重視している。

## 依存関係

- Agent Skills形式に対応する実行環境を想定。既定のアプリ構成はNext.js、React、TypeScript、Tailwind、Supabase、Stripe、Vercel。既存リポジトリでは構成に合わせる方針。ui-ux-pro-maxとfrontend-designは任意の補助スキルと記載されている。

## 実行条件

- READMEはClaude Code向けに構築され、Codexなどの対応環境にも移植可能と説明している。Codexではスキルを ~/.codex/skills に配置する。プロジェクト指示ファイルには環境に応じてCLAUDE.mdまたはAGENTS.mdを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code向け手順は `git clone https://github.com/Naveen-95/saas-skills.git` に続いて `cp -r saas-skills/saas-builder saas-skills/product-blueprint saas-skills/saas-maintainer ~/.claude/skills/`。Codexでは同じ3フォルダを ~/.codex/skills にコピーする。開発、バグ修正、機能設計の依頼から自動起動するか、明示的に呼び出す。

## 変更履歴

- 2026-12-22: 初回登録
