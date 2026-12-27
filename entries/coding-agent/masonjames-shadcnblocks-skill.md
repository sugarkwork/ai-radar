---
name: "Shadcnblocks-Skill"
genre: "coding-agent"
url: "https://github.com/masonjames/Shadcnblocks-Skill"
repo: "masonjames/Shadcnblocks-Skill"
license: "MIT"
stars: 39
language: "Shell"
created: "2026-01-29"
updated: "2026-01-30"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37
archived: false
flags: ["unverified"]
risk_notes: "ShadcnBlocks APIキーは有料プランが必要とREADMEに記載。READMEにある機能説明は作者の記述で、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2124722386448925040"]
fetched_at: "2026-12-27T07:51:30.461466+00:00"
---

# Shadcnblocks-Skill

## 出来ること

- READMEによると、このClaude Code SkillはShadcnBlocksの1,338個のブロックと1,189個のコンポーネントのカタログ情報を提供し、フロントエンド作業に合う候補の選択やセットアップを支援する。ブロックはページセクション、コンポーネントは再利用可能なUI要素として説明されている。

## 目的・背景

- フロントエンド作業で既存のUIブロックやコンポーネントを探し、導入するための知識と手順をClaude Codeに提供するSkill。

## 依存関係

- README記載の前提は、React/Next.jsなどshadcn/uiを利用できるプロジェクト、設定済みのTailwind CSS、初期化済みのshadcn/ui、ShadcnBlocks APIキー。自動セットアップにはjqが必要。1Password CLIは任意。

## 実行条件

- README記載のインストール手順は `claude plugin marketplace add masonjames/Shadcnblocks-Skill` と `claude plugin install shadcnblocks`。セットアップではプロジェクト内で `bash scripts/setup-shadcnblocks.sh /path/to/your/project` を実行し、例として `npx shadcn add @shadcnblocks/hero125` でブロックを追加する。APIキーは環境変数 `SHADCNBLOCKS_API_KEY` または任意の1Password参照から設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude CodeにGitHubマーケットプレイスを追加し、プラグインをインストールする。2. 対象プロジェクトでshadcn/uiを初期化し、README記載の方法でAPIキーを設定する。3. `bash scripts/setup-shadcnblocks.sh /path/to/your/project` を実行する。4. `npx shadcn add @shadcnblocks/hero125` などでブロックを追加する。

## 変更履歴

- 2026-12-27: 初回登録
