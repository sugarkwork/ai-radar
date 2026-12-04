---
name: "How the Claude Code team thinks about verification"
genre: "article"
url: "https://x.com/i/article/2122515769007435776"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "約90%のコードをClaudeが書いてレビューする、独立graderで成功率が最大10ポイント向上したという数値は著者によるチーム内の説明で、記事内に評価方法の詳細はない。独立した実測結果とは扱わない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/addyosmani/status/2122590683055993308"]
fetched_at: "2026-12-02T19:37:50.273392+00:00"
---

# How the Claude Code team thinks about verification

## テーマ

- コーディングエージェントが自分の変更を証拠で検証するためのテスト設計と、検証ルールの信頼性を保つ運用。

## 著者の主張

- 著者は、E2Eテスト、プロパティテスト、差分テストを有用な投資先として紹介する。実アプリを起動してユーザーの操作を通し、反復可能な確認手順はリポジトリ内の `.claude/skills/` に `verify` スキルとして記述する方法を説明。失敗したチェックはエージェントが修正を試み、3ラウンド後も失敗する場合は人に引き継ぐ。また、判定対象の変更がその判定ルールを書き換えられないようにし、ゲート導入時は誤検知を観察できるモードから始めるなど、検証器自体を評価・保守する手順を述べている。

## 裏取り・注意点

- AnthropicのClaude開発者ブログで著者名、記事本文、2026-11-16の公開日を確認。記事はチーム内部の実践を著者が説明したもので、約90%のコード作成・レビューや成功率の最大10ポイント向上などの数値は独立検証された結果としては示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [原記事（X Article）](https://x.com/i/article/2122515769007435776) · [Anthropic Claude開発者ブログ掲載記事](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

## 変更履歴

- 2026-12-04: 初回登録
