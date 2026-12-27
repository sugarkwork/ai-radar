---
name: "SkillSwitch"
genre: "coding-agent"
url: "https://github.com/DargonLee/skill-switch"
repo: "DargonLee/skill-switch"
license: "unknown"
stars: 100
language: "TypeScript"
created: "2026-03-23"
updated: "2026-05-01"
forks: 11
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16301
archived: false
flags: ["unverified"]
risk_notes: "READMEのReleasesリンクはYOUR_USERNAMEのままで、実際の配布先を確認できない。macOSの初回起動回避策として未署名アプリの隔離属性を削除するコマンドが記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124561548278440340"]
fetched_at: "2026-12-27T04:45:10.509138+00:00"
---

# SkillSwitch

## 出来ること

- Claude Code、Codex CLI、Gemini CLI、Cursor、Windsurf向けのSkillをまとめて管理するデスクトップアプリ。インストール済みSkillの閲覧、全体・プロジェクト単位の有効状態管理、リポジトリからのSkillの発見・インストール・アンインストール、Skillの作成、スナップショットによるバックアップと復元に対応するとREADMEは説明している。GitHubへのSSHプッシュ機能も記載されている。

## 目的・背景

- READMEでは、複数のAIコーディング助手にまたがるSkillファイルを一元管理するツールとして紹介されている。

## 依存関係

- README記載の技術構成は、React 18、TypeScript 5、Vite 6、Tauri 2（Rust）、CSS Modules、pnpm。開発時の依存インストール手順は `pnpm install`。

## 実行条件

- READMEはmacOS、Windows、Linux向けのデスクトップアプリを案内しているが、ReleasesのURLが `YOUR_USERNAME` のプレースホルダーのため、実際の配布物と対応版は確認できない。macOSでは未署名のため初回起動時にブロックされる場合があるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合は、リポジトリで `pnpm install` を実行し、`pnpm tauri dev` で開発サーバーを起動する。ビルドは `pnpm tauri build`。READMEはインストール済みSkillの操作、Skillの作成、スナップショットの作成・復元も機能として挙げている。

## 変更履歴

- 2026-12-27: 初回登録
