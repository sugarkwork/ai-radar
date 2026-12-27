---
name: "Introducing Claude Ship"
genre: "coding-agent"
url: "https://claude.com/resources/articles/introducing-claude-ship"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿にあるClaude Code・GitHub CLI・gitの最低バージョン、Windowsでの制限、無料・Proプランの条件や料金は、今回確認した公式記事・Claude Code資料では確認できていません。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/lixinbao_X/status/2124994557150437870"]
fetched_at: "2026-12-27T18:31:14.560395+00:00"
---

# Introducing Claude Ship

## テーマ

- AnthropicがClaude Shipを紹介する公式記事。Claude ShipはGitHub上のプルリクエスト向け機能群で、Code Review、PR Steward、Claude Approvalsから構成される。

## 著者の主張

- 記事によると、Code Reviewはプルリクエストをレビューし、PR Stewardは失敗したCIチェック、マージ競合、レビューの指摘への対応を支援する。PR Stewardは承認やマージを行わない設計とされる。Claude Approvalsはリポジトリ内のポリシーに基づいて承認判断を行う。記事はCode Reviewを一般提供、PR StewardとClaude Approvalsをベータと説明している。これらはAnthropicによる機能説明で、独立した効果測定ではない。

## 裏取り・注意点

- 公式記事には、Claude Codeで変更を用意して`/ship`を実行する方法、および管理者がOrganization settingsからリポジトリ単位で機能を有効化し、レビュー水準・実行条件・利用上限を設定する方法が記載されている。公式Claude Code資料も、Team・Enterpriseプラン、GitHubリポジトリ、トークン使用量に応じた課金、Zero Data Retention・HIPAA設定・顧客管理暗号鍵がある組織での利用不可を説明している。AIが不具合や脆弱性を見逃す可能性があり、マージ可否は権限とGitHubのブランチルールにも依存する。投稿に記載された各CLIの最低バージョン、Windows上の制限、個人プラン料金などは今回確認した公式資料では裏付けられていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Introducing Claude Ship」およびClaude Code公式ドキュメント「Claude Ship」。

## 変更履歴

- 2026-12-27: 初回登録
