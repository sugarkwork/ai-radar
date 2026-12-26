---
name: "AIが書いたドキュメントの読みづらさをGitHub Actionsで指摘する"
genre: "coding-agent"
url: "https://zenn.dev/morisawa/articles/natural-japanese-github-actions"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "手順は記事に記載されていますが、こちらでは実行・再現性を確認していません。記事中の効果説明は筆者の報告です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136084224964751720"]
fetched_at: "2026-12-26T22:25:47.373340+00:00"
---

# AIが書いたドキュメントの読みづらさをGitHub Actionsで指摘する

## テーマ

- Claude CodeをGitHub Actionsで動かし、プルリクエストに含まれるMarkdownの読みづらい箇所を指摘させる設定方法。記事では、natural-japaneseプラグインとレビュー手順を記した自作Agent Skillを組み合わせています。

## 著者の主張

- 筆者は、変更されたMarkdown行だけを対象にし、ファイル自体は書き換えず、指摘と書き換え案を返す構成を紹介しています。また、対応を求める指摘はインラインコメント、それ以外の所見はPR全体へのコメントにまとめるよう指示しています。筆者によると、同社のドキュメント用リポジトリでも内容レビューと組み合わせて利用しています。

## 裏取り・注意点

- 記事本文に、GitHubアプリのインストール、トークン登録、workflow YAML、レビュー用SKILL.mdの例が掲載されています。記事はClaude Pro/Max/Team契約またはAnthropic APIキーをトークン利用条件として説明しています。記事中のデモや社内利用の説明は筆者の報告で、独立した実測ではありません。手順の実行・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [モリサワ Tech Blog（記事本文・公開日）](https://zenn.dev/morisawa/articles/natural-japanese-github-actions)

## 変更履歴

- 2026-12-26: 初回登録
