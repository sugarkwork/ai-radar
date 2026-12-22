---
name: "How the Claude Code team thinks about verification"
genre: "article"
url: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
published: "2026-11-16"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2122551554011979974"]
fetched_at: "2026-12-22T13:41:40.685655+00:00"
---

# How the Claude Code team thinks about verification

## テーマ

- Claude Codeの変更をE2E・性質ベース・差分テストで検証し、失敗時の対応と検証ルールの独立性を管理する方法。

## 著者の主張

- 著者Addy Osmaniは、アプリの起動・操作・確認方法をリポジトリの .claude/skills/ に verify スキルとして記録し、コミット前に実行する運用を紹介する。チェックが3回の修正・確認を経ても失敗する場合は人に引き継ぐ。性質ベーステストでは不変条件を定義して入力を生成し、差分テストでは旧版と新版に同じ入力を与え、許容する差を整理する。検証ルールは変更対象から書き換えられない基準ブランチに置く。新しいコミット制限はまず観察モードで誤検知を調べるという。

## 裏取り・注意点

- 記事本文で手順とチームの運用説明を確認した。品質改善や並列運用に関する効果は著者の報告。unverified。実用性と再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Addy Osmani, How the Claude Code team thinks about verification, 2026-11-16. https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/

## 変更履歴

- 2026-12-22: 初回登録
