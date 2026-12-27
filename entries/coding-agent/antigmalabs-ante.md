---
name: "Ante"
genre: "coding-agent"
url: "https://github.com/AntigmaLabs/ante"
repo: "AntigmaLabs/ante"
license: "Apache-2.0"
stars: 2589
language: "Rust"
created: "2025-12-23"
updated: "2026-12-25"
forks: 88
open_issues: 12
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 110105
archived: false
flags: ["unverified"]
risk_notes: "READMEは投稿の「ランタイム依存なし」とローカル実行を説明している一方、ローカルモデルや推論エンジンが不足時に自動ダウンロードされるとも記載している。投稿の「約15 MB」はREADME本文でも述べられているが、配布バイナリの実測は未確認。投稿にあるJSONL出力・再開可能なセッションの詳細は、提供されたREADME抜粋では確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131292230140981388"]
fetched_at: "2026-12-27T19:42:54.625441+00:00"
---

# Ante

## 出来ること

- 公式READMEによると、Anteはモデルを組み合わせて使うコーディングエージェント用ハーネスで、ターミナルの対話型TUI、headless CI、Zed・JetBrainsのACP、Slack・DiscordのGateway、SDK経由での利用方法がある。Anthropic、OpenAI、Gemini、DeepSeek、Grok、OpenRouter、カスタムエンドポイントのAPIキー利用と、組み込み推論によるローカル実行を記載。ローカル実行ではGGUFファイルやカタログ上のモデルを指定でき、モデルと推論エンジンがなければ自動取得すると説明している。

## 目的・背景

- READMEでは、特定の共同学習モデルや固定プロンプトではなく、モデルに依存しないハーネスを提供する設計方針を説明している。性能比較やリソース使用量の数値も掲載されているが、ここでは作者側の評価・主張として扱い、独立検証済みの結果とはみなさない。

## 依存関係

- READMEは配布物について「zero runtime dependencies」と記載。ローカルモデル実行では、推論エンジンとモデルが未取得の場合に自動ダウンロードされる。`/term`で他のエージェントCLIを操作する機能にはtmuxと利用する各CLIが必要と記載されている。

## 実行条件

- READMEの例では、シェルからインストールスクリプトを実行し、`ante`でTUIを起動する。ローカルモデルは`ante --offline-model qwen3.8-27b -p "add error handling"`などで指定可能と記載。APIプロバイダー利用には利用者自身のAPIキーを使う。ハードウェア要件、対応OSの一覧、各プロバイダーの利用条件は提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例：`curl -fsSL https://ante.run/install.sh | bash`でインストールし、`ante`で対話型TUIを起動。ローカル実行例は`ante --offline-model qwen3.8-27b -p "add error handling"`。コマンドは公式READMEの記載であり、この確認では実行していない。

## 変更履歴

- 2026-12-27: 初回登録
