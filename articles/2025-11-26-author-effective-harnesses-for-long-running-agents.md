---
name: "Effective harnesses for long-running agents"
genre: "article"
url: "https://www.anthropic.com/research/effective-harnesses-for-long-running-agents"
published: "2025-11-26"
flags: ["unverified"]
risk_notes: "記事はAnthropicによる内部実験と特定のWebアプリ開発デモを説明するもので、記載された手法の一般的な実用性や再現性は独立に確認されていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:27:32.538888+00:00"
---

# Effective harnesses for long-running agents

## テーマ

- 複数のコンテキストウィンドウにまたがる長時間のエージェント作業で、セッション間の状態引き継ぎと段階的な進捗を支えるハーネス設計。

## 著者の主張

- Anthropicは、初回に作業環境・進捗ファイル・初期Gitコミットなどを整えるinitializer agentと、その後に一度に一つの機能を進め、構造化された更新を残すcoding agentを使う方法を紹介している。記事では、機能要件をJSONの一覧にし、未完了の高優先度機能を選ぶこと、進捗ファイルとGit履歴を次セッションの引き継ぎに使うこと、変更後に進捗を記録することを説明する。また、Webアプリの例では、開発サーバーを起動し、ブラウザー自動化で基本機能をエンドツーエンド確認してから次の機能に着手する手順を示す。これらは著者による実験・経験の報告であり、独立実測の結果ではない。

## 裏取り・注意点

- 公式記事の公開日と記載内容を確認。記事自身が、提示した方法は一つの解決策であり、単一の汎用エージェントと複数の専門エージェントのどちらが有効かなど未解決の問いがあると述べている。Webアプリ向けデモの説明であり、他分野への適用は将来の可能性として記されている。実用性・再現性は独立に未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

## 変更履歴

- 2026-12-24: 初回登録
