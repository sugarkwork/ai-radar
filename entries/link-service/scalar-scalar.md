---
name: "Scalar"
genre: "link-service"
url: "https://github.com/scalar/scalar"
repo: "scalar/scalar"
license: "MIT"
stars: 16595
language: "TypeScript"
created: "2023-08-16"
updated: "2026-12-24"
forks: 1018
open_issues: 70
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 562818
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135730896804483250"]
fetched_at: "2026-12-24T05:26:22.163426+00:00"
---

# Scalar

## 出来ること

- OpenAPI/Swagger文書から対話型APIリファレンスを表示し、APIテストツールと複数言語・フレームワーク向けコード例を提供するとREADMEに記載。READMEは別途、OpenAPI向けのオフライン優先APIクライアントも案内している。

## 目的・背景

- APIリファレンスの表示とAPI開発時のリクエストテストをまとめ、既存のWebフレームワークに統合する用途として紹介されている。

## 依存関係

- HTML/JS手順では、ブラウザーから jsDelivr CDN の `@scalar/api-reference/esm.js` を読み込む。プロキシURLの設定例も示されている。

## 実行条件

- READMEのHTML例は単一HTMLファイルで利用でき、ビルド工程は不要と説明されている。例ではOpenAPI文書のURLを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLに `#app` 要素を置き、`https://cdn.jsdelivr.net/npm/@scalar/api-reference/esm.js` から `createApiReference` を読み込む。`createApiReference('#app', { url: 'OpenAPI文書のURL', proxyUrl: 'https://proxy.scalar.com' })` の形で初期化する。README掲載例の文書URLは `https://registry.scalar.com/@scalar/apis/galaxy?format=json`。

## 変更履歴

- 2026-12-24: 初回登録
