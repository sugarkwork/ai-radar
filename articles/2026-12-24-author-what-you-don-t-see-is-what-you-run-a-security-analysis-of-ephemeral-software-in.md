---
name: "What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents"
genre: "article"
url: "https://arxiv.org/abs/2612.41217"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "要旨に記載された観測値と実験結果は論文著者の報告であり、この登録では独立再現していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FSFG/status/2136760228003696794"]
fetched_at: "2026-12-26T10:30:26.361890+00:00"
---

# What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents

## テーマ

- AIコーディングエージェントが書く、または取得して実行し、提出する変更には含めない一時的なコード（論文の用語で ephemeral software）が、開発者環境やCIの秘密情報を漏えいさせうる問題を扱う。

## 著者の主張

- 著者は、公開GitHub Agentic Workflowsの変更提案を伴う12,646回の実行の約4割で、エージェントが一時的なプログラムの実行をシェルに依頼したと報告する。また、脅威検知器の入力やエージェントの記録に実行プログラム全体が残らない例、依存パッケージを介した秘密情報送信の実験を記述し、コンテナ外で記録した送信要求・モデル応答・ダウンロード内容が調査に役立ったとしている。これらは論文の要旨に記載された著者の調査・実験結果である。

## 裏取り・注意点

- arXivの掲載ページで論文の題名、著者、20ページの論文であること、要旨と投稿日を確認した。要旨の数値や実験結果は著者報告であり、本登録では独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.41217

## 変更履歴

- 2026-12-26: 初回登録
