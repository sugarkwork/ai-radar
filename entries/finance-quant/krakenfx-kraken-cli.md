---
name: "Kraken CLI"
genre: "finance-quant"
url: "https://github.com/krakenfx/kraken-cli"
repo: "krakenfx/kraken-cli"
license: "MIT"
stars: 1162
language: "Rust"
created: "2026-03-06"
updated: "2026-12-10"
forks: 153
open_issues: 13
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 3913
archived: false
flags: ["unverified"]
risk_notes: "READMEのペーパートレードはライブ価格を使ったシミュレーションとして説明されている。実取引の収益性やバックテスト成績を示す根拠は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:21:13.024528+00:00"
---

# Kraken CLI

## 出来ること

- Krakenの市場データ取得、現物・先物のペーパートレード、実注文を端末から操作できる。MCPを通じてCodexなどのAIエージェントにも接続可能。READMEでは、ペーパートレードはライブ価格とシミュレーション資金を使い、アカウント不要と説明されている。

## 目的・背景

- Krakenを端末や対応するAIエージェントから利用するためのCLI。市場データやペーパートレードは認証情報なしで開始でき、実注文には認証が必要。

## 依存関係

- READMEに記載された導入方法は、リリースのインストーラーをシェルで実行する方法。MCP連携ではkraken-mcpをクライアントに設定する。個別の依存ライブラリ一覧は確認できない。

## 実行条件

- READMEではmacOSとLinuxをサポートし、WindowsではWSLを使用するとしている。市場データとペーパートレードはアカウント不要。実注文にはサインインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法でインストールし、`source "$HOME/.cargo/env"` の後に `kraken ticker BTCUSD` を実行する。ペーパートレードはワークスペースをpaperモードで作成し、`KRAKEN_WORKSPACE`を設定して注文する。実注文を行う前に、利用者自身の端末で `kraken auth login` を実行する手順が示されている。

## 変更履歴

- 2026-12-24: 初回登録
