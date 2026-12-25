---
name: "System One for TypeScript"
genre: "agent-framework"
url: "https://github.com/iamaamir/system-one"
repo: "iamaamir/system-one"
license: "unknown"
stars: 78
language: "TypeScript"
created: "2026-09-22"
updated: "2026-12-11"
forks: 6
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 33
size_kb: 2824
archived: false
flags: ["unverified"]
risk_notes: "README内のQuickstart例でbaseUrlが非公開URLに置き換えられ、APIキーも伏せられているため、その箇所は掲載されたままでは実行できない。READMEの対応プロバイダー試験やPiエージェント実行の記述は作者による報告で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133193140974538816"]
fetched_at: "2026-12-25T23:29:09.495096+00:00"
---

# System One for TypeScript

## 出来ること

- READMEによると、`system-one`はプロバイダー中立のTypeScriptランタイムで、`choice`・`noul`・`score`の型付きビルダー、共有状態に対する複数種類の質問、互換性のある`/v1/systemone`エンドポイント向けHTTPプロバイダー、厳格なプロトコル検証、決定的なモックプロバイダーを提供する。Pi拡張`pi-system-one`は、これらの判断をまとめて行う`system_one`ツールを公開する。

## 目的・背景

- アプリケーション側の判断コードを特定のプロバイダーに結び付けず、TypeSafe Jev、Reflex、互換エンドポイント、独自の`SystemOneProvider`実装の間でプロバイダーを交換できる境界を提供することが目的。ルーティング戦略、信頼度しきい値、自動エスカレーション、リトライ、フォールバックはコアの責務に含めず、アプリケーション側に委ねるとREADMEは説明している。

## 依存関係

- READMEにはコアパッケージ`system-one-core`とPi拡張`pi-system-one`が記載され、依存方向はPi拡張からコアへの一方向と説明されている。パッケージ導入例は`npm install system-one-core`、Pi拡張は`pi install npm:pi-system-one`。

## 実行条件

- READMEはTypeScriptランタイムとして説明し、開発手順に`npm install`、`npm test`、`npm run typecheck`を記載している。TypeSafeのライブ契約テストには`SYSTEM_ONE_TEST_TYPESAFE=1`と`TYPESAFE_API_KEY`、Reflexのテストには`SYSTEM_ONE_TEST_REFLEX=1`と`:8008`で動くローカルReflexサーバーを示す。READMEには必要なNode.js等のバージョン指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install system-one-core`でコアを導入する。
2. `SystemOne`と`HttpSystemOneProvider`、`choice`・`noul`・`score`を読み込み、プロバイダーを作って`new SystemOne({ provider })`に渡す。
3. `evaluate`に`state`と質問オブジェクトを渡し、`result.answers`を読む。
4. TypeSafe Jevを使う例では、同じ判断コードを保ったまま`baseUrl`、APIキー、`defaultModel: "jev-latest"`を設定する。README内のQuickstart先頭例はURLが非公開表記に置換されており、そのまま実行できない。

## 変更履歴

- 2026-12-25: 初回登録
