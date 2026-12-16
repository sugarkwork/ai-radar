---
name: "Jev Trade"
genre: "finance-quant"
url: "https://github.com/aowang-ai/jev-trade"
repo: "aowang-ai/jev-trade"
license: "unknown"
stars: 234
language: "TypeScript"
created: "2026-09-17"
updated: "2026-12-14"
forks: 40
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 29
size_kb: 685
archived: false
flags: ["unverified"]
risk_notes: "READMEは実取引の成績や運用上の安全性を独立に証明するものではない。READMEによると、ライブキーをtestnetまたはmainnetで使うと実注文が送信される。まずdry runを使い、mainnet設定と鍵の扱いに注意すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132830748084212010"]
fetched_at: "2026-12-16T15:31:59.506434+00:00"
---

# Jev Trade

## 出来ること

- 公式READMEによると、Hyperliquidの板情報を各tickで読み、Jevがopen、close、holdを判断する取引ボット。BTC、ETH、SOL、DOGE、BNBをそれぞれ独立したスリーブとして扱う。エントリーにはpost-onlyの指値、決済にはIOC注文を使う構成が説明されている。READMEはライブ取引画面も案内している。これらはREADMEの説明であり、取引成績や独立した動作検証を示すものではない。

## 目的・背景

- READMEは、Jevの判断とHyperliquidへの注文実行を組み合わせたボットとして紹介している。A2M managed executionを使う構成では、ボットに取引所の秘密鍵を置かずに注文を実行する方式を説明している。READMEによれば、判断には署名が付き、ボットとブラウザーでオフライン検証できる。

## 依存関係

- READMEに記載された構成はBun 1.2以上、ボット用のBun、ダッシュボード用のNext.js、Hyperliquid接続、Jev APIプロバイダー（TypeSafeまたはVercel AI Gateway）。A2M managed executionを選ぶ場合は`@a2m-protocol/sdk`と`@a2m-protocol/core`を使う。

## 実行条件

- READMEのdry run手順は`.env`を作成し、`bun install`後に`bun run start`を実行するもの。`PRIVATE_KEY`がない場合は実際の板情報と判断を使い、約定をシミュレートする。既定の`MODEL=mock`はモメンタムの代替で、APIキー不要。Jevを使う場合は`MODEL=jev`とTypeSafeまたはGatewayのAPIキーを設定する。READMEでは`HL_TESTNET=true`が既定で、`false`はmainnetと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたdry run手順：
```sh
cp .env.example .env
bun install
bun run start
```
ダッシュボードを起動する場合は別ターミナルで次を実行する。
```sh
cp web/.env.example web/.env.local
bun run dev:web
```
Jevを使う場合は`.env`で`MODEL=jev`、`JEV_PROVIDER=typesafe`、`TYPESAFE_API_KEY`を設定する。READMEは、実注文を送るライブキーを使う前にdry runを始めるよう案内している。

## 変更履歴

- 2026-12-16: 初回登録
