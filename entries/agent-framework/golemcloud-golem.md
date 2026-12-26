---
name: "Golem"
genre: "agent-framework"
url: "https://github.com/golemcloud/golem"
repo: "golemcloud/golem"
license: "unknown"
stars: 1547
language: "Rust"
created: "2023-11-24"
updated: "2026-12-26"
forks: 216
open_issues: 99
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 809372
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「モデル呼び出し、ツール呼び出し、HTTPリクエストを追記型oplogに記録」という詳細は、確認できたREADMEでは裏付けられません。READMEは中断後に記録済み結果を使って復旧すると説明しています。ライセンス本文は確認できず、ライセンス条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132841079225692360"]
fetched_at: "2026-12-26T08:32:41.204997+00:00"
---

# Golem

## 出来ること

- アプリ、サービス、AIエージェントをWebAssembly VM上で動かすアプリケーションクラウド。durable actorやfunctionを使い、中断した処理を記録済みの結果から復旧するとREADMEは説明しています。

## 目的・背景

- READMEでは、処理の中断から復旧できること、コードに与える権限をランタイムが強制できること、アイドル状態のactorが計算資源を解放して状態を保持できることを用途として説明しています。これらはREADME上の説明で、独立した実測結果ではありません。

## 依存関係

- READMEのTypeScript例ではNode.js 24.11以降とnpm 11.6.2以降が必要です。初回のサーバー起動時に組み込みツールとプラグインをダウンロードすると記載されています。

## 実行条件

- READMEはGolem 1.6.5と利用する言語のツールチェーンのインストールを案内しています。TypeScriptのほか、Effect TypeScript、Rust、Scala、MoonBit、Goのquickstartを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のTypeScript例では、`golem server run`でローカルサーバーを起動し、別ターミナルで`golem new --template ts --yes counter-example`、`cd counter-example`、`golem build`、`golem deploy --yes`を実行します。その後`golem actor invoke 'CounterAgent("my-counter")' increment`を2回実行し、サーバーを同じデータディレクトリで再起動して同じ呼び出しを行うと、カウンターが3を返す手順です。

## 変更履歴

- 2026-12-26: 初回登録
