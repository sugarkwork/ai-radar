---
name: "A practical guide to shipping with Claude Code"
genre: "article"
url: "https://claude.dev/blog/the-work-after-you-open-a-pr/"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "記事内の手順と機能説明を掲載。記事記載の内容について、別環境での実用性・再現性は未確認。著者はClaude Codeがバグやセキュリティ問題を見逃す可能性を明記しており、既存のテスト、スキャナー、レビューを継続するよう述べている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/snwiki238337/status/2125494949001265173"]
fetched_at: "2026-12-28T15:43:44.281534+00:00"
---

# A practical guide to shipping with Claude Code

## テーマ

- Claude Codeを使って、PR作成後のCI失敗、レビューコメント、ブランチ競合などのフォローアップを進める手順。個人のPRから始め、リポジトリ内のルール整備、チームでの導入へ段階的に広げる構成。

## 著者の主張

- 著者は `/code-review`、`/ship`、`/steward` を使ったPR対応と、`CLAUDE.md`、`REVIEW.md`、verifyおよびstewardスキルへのルール整理を提案している。同じ種類の指摘が複数のPRで繰り返された後にルール化し、チーム導入時はobserve modeの結果と人間のレビューを一定期間比較する方法も説明している。これらは著者による手順・推奨であり、独立実測の結果ではない。

## 裏取り・注意点

- 記事本文にはコマンド例、設定例、実行条件と制約が記載されている。記事の説明によると、ローカルのwatchはGitHub CLIへのログイン、PR作成者であること、セッションを開いた状態などが必要で、利用枠またはAPI料金を消費する。信頼できるリポジトリでのみ使うよう注意を促し、Claudeがマージや強制pushを行わない制約にも例外・残余リスクがあると説明している。機能の現在の提供条件や別環境での再現性はこの記事だけでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Addy Osmani, “A practical guide to shipping with Claude Code,” https://claude.dev/blog/the-work-after-you-open-a-pr/（記事表示の公開日: 2026-11-24）。

## 変更履歴

- 2026-12-28: 初回登録
