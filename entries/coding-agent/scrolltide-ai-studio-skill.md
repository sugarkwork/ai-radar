---
name: "Scrolltide AI Studio"
genre: "coding-agent"
url: "https://github.com/scrolltide/ai-studio-skill"
repo: "scrolltide/ai-studio-skill"
license: "unknown"
stars: 1792
language: "JavaScript"
created: "2026-11-23"
updated: "2026-12-22"
forks: 201
open_issues: 4
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 24711
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のリポジトリライセンスはunknown。READMEはスキルの指示・スタイル・パターン・スクリプトをMITとし、同梱ビルドと取得アセットには別の利用条件を示している。個別のLICENSE本文は確認できていない。実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Venomz0_/status/2135213396421193962"]
fetched_at: "2026-12-23T03:15:31.166194+00:00"
---

# Scrolltide AI Studio

## 出来ること

- READMEによると、Claude向けスキルとして、スクロールに連動するWebページ制作を支援する。12個のビルド例、スクロールパターンのコード、スタイル資料、Playwrightによるチェック用スクリプトを同梱すると説明している。Claudeにコードの代わりに他のAIビルダー向けプロンプトを作らせる使い方も記載されている。

## 目的・背景

- READMEは、一般的なランディングページのセクション表示やフェードにとどまらず、スクロール操作でカメラ移動やルート描画などが起きるページ制作を目的として説明している。ビルド例から始め、依頼内容に合わせて変更し、スクロール全体を確認する手順を紹介している。

## 依存関係

- スクリーンショット確認用スクリプトにはNodeとPlaywrightが必要とREADMEに記載されている。プロジェクトごとの導入例は `npm i -D playwright && npx playwright install chromium`。

## 実行条件

- READMEに記載された導入先はClaude Code、Claude.ai、デスクトップアプリ。Claude.aiとデスクトップアプリではスキルのZIPをアップロードし、コード実行を有効にする必要があるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `/plugin marketplace add scrolltide/ai-studio-skill`、続けて `/plugin install ai-studio@scrolltide` を実行する。手動導入の場合は `skills/scrolltide-ai-studio` を `~/.claude/skills/`（全プロジェクト）または `.claude/skills/`（単一プロジェクト）へコピーする。スクリーンショット確認を使う場合は、README記載のPlaywright導入コマンドをプロジェクトで実行する。

## 変更履歴

- 2026-12-23: 初回登録
