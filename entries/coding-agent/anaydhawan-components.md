---
name: "Components"
genre: "coding-agent"
url: "https://github.com/AnayDhawan/Components"
repo: "AnayDhawan/Components"
license: "unknown"
stars: 20
language: "JavaScript"
created: "2026-06-18"
updated: "2026-12-28"
forks: 7
open_issues: 2
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 30
size_kb: 16422
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、実環境での動作は未確認。投稿文の「39種」に対しREADMEは「42 showpiece effects · 12 plain fallbacks」と記載しているため、掲載数はREADMEの記載に従った。README記載のApache-2.0はこのリポジトリのライセンスであり、取得する各コンポーネントのライセンスは上流ごとに異なる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/awe0_io/status/2125906887766159462"]
fetched_at: "2026-12-31T01:46:00.667777+00:00"
---

# Components

## 出来ること

- READMEでは、Claude Code向けのスキルとして、希望する演出を伝えると5つのReact＋Tailwindコンポーネントライブラリから該当コンポーネントを取得し、依存関係を導入してブランドトークンに合わせると説明されている。README記載の収録数は42 showpiece effectsと12 plain fallbacks。レジストリ取得方法、ブランド適応、依存関係や各ライブラリのファイル配置に関する参照資料も含む。

## 目的・背景

- READMEは、スクロール連動の3D MacBookやWebGL地球儀のような演出を手作業で作る負担を減らし、古くなったコードのコピーを避けるための「sourcing skill」と説明している。コンポーネントのコードを固定コピーとして抱えず、ビルド時に上流から取得する方針。

## 依存関係

- READMEによると、スキル単体は依存関係なしで利用可能。取得した演出を使う場合のReact、Tailwind、shadcn CLI、peer dependencyの版情報はリポジトリ内のreferences/dependencies.mdに案内されている。

## 実行条件

- READMEの手順はリポジトリをcloneし、SKILL.md、components.json、referencesをプロジェクトの.claude/skills/componentsへコピーする方法を示す。PowerShell向けの手順も掲載。グローバル利用では~/.claudeへの配置が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneして、SKILL.md、components.json、referencesをプロジェクトの.claude/skills/componentsへコピーする。その後、エージェントに「add a macbook-scroll hero」など希望する演出を依頼する。READMEは、エージェントが該当演出を選び、ライブラリのレジストリコマンドを実行して依存関係を導入し、デザインに適応すると説明している。

## 変更履歴

- 2026-12-31: 初回登録
