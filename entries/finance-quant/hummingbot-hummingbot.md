---
name: "Hummingbot"
genre: "finance-quant"
url: "https://github.com/hummingbot/hummingbot"
repo: "hummingbot/hummingbot"
license: "Apache-2.0"
stars: 21424
language: "Python"
created: "2019-04-02"
updated: "2026-11-27"
forks: 5183
open_issues: 212
commits_30d: 65
commit_cadence: "daily"
commits_90d: 100
size_kb: 568565
archived: false
flags: ["unverified"]
risk_notes: "READMEにある「過去1年間でユーザーが140以上の取引 venues で340億ドル超の取引高を生み出した」という数値は配布者の主張であり、独立検証していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/51bodila/status/2126442784148337083"]
fetched_at: "2026-11-29T01:37:59.714927+00:00"
---

# Hummingbot

## 出来ること

- 複数の中央集権型・分散型取引所で動かす自動売買戦略を設計・実行する framework。Pythonの単一ファイル戦略、再利用可能なController、注文管理用Executor、従来型のV1戦略を提供する。hbot CLIではボットの起動・停止、設定の作成・調整、取引・損益・ログ・状態の確認ができる。READMEはCondorを、Hummingbot APIを介してLLMの意思決定と決定論的な取引実行を接続するAI harnessとして紹介している。

## 目的・背景

- READMEでは、アルゴリズム取引の知識とコードへの貢献を共有するコミュニティを通じて、高頻度取引を広く利用可能にすることをミッションとしている。README記載の利用者取引高は配布者の報告で、独立確認はしていない。

## 依存関係

- ソースからhbot CLIを導入する手順ではAnacondaまたはMinicondaが必要。Docker手順ではDocker Composeを使用する。Gatewayを含める場合はDEX middlewareが追加される。

## 実行条件

- ソース導入はリポジトリをcloneし、make installでconda環境作成・拡張機能のビルド・hbot CLIのセットアップを行い、conda activate hummingbot後にhbotを実行する。Dockerではmake setup、make deployを使う。初回のhbot利用時は取引所APIキーを暗号化するkeystore passwordを設定する。ペーパートレード例はBinanceのライブ市場データを使って取引をシミュレートし、APIキーは不要。実取引例は取引所APIキーを接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース導入の場合、READMEの手順は `git clone https://github.com/hummingbot/hummingbot.git`、`cd hummingbot`、`make install`、`conda activate hummingbot`、`hbot --help`。ペーパートレードは `hbot create simple_pmm --name conf_paper_bot.yml --set exchange=binance_paper_trade --set trading_pair=BTC-USDT` の後に `hbot start conf_paper_bot.yml`、状態確認は `hbot status`、停止は `hbot stop`。

## 変更履歴

- 2026-12-04: 初回登録
