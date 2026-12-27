---
name: "Schemathesis"
genre: "eval"
url: "https://github.com/schemathesis/schemathesis"
repo: "schemathesis/schemathesis"
license: "MIT"
stars: 3939
language: "Python"
created: "2019-08-19"
updated: "2026-12-27"
forks: 253
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 147641
archived: false
flags: ["unverified"]
risk_notes: "READMEは実リクエストがデータを作成・変更・削除すると記載し、本番環境ではなく開発またはステージング環境を使うよう案内しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136865371554754908"]
fetched_at: "2026-12-27T03:19:30.984111+00:00"
---

# Schemathesis

## 出来ること

- READMEによると、OpenAPI、GraphQL、gRPC、SOAP APIのスキーマからテスト入力を生成し、サーバー応答に適応させ、操作を連鎖させたワークフローをテストできます。CLI、Pythonテスト、CI/CDでの利用例も掲載されています。

## 目的・背景

- READMEは、APIのエッジケースでのエラー、スキーマと応答の不一致、入力検証の抜け、操作をまたぐ状態依存の不具合などを検出対象として挙げています。検出効果はプロジェクトREADMEの説明であり、ここでは独立に評価していません。

## 依存関係

- READMEはHypothesisを基盤ライブラリとして挙げています。gRPC利用例では schemathesis[grpc]、SOAP利用例では schemathesis[soap] の追加指定があります。

## 実行条件

- READMEには uv tool install schemathesis によるCLI導入例と、uv add --dev schemathesis によるPythonプロジェクトへの追加例があります。テストには対象APIのスキーマURLを指定します。READMEは、テストリクエストがデータを作成・変更・削除するため、開発またはステージング環境を使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI例: `uv tool install schemathesis` の後、`schemathesis run https://your-api.com/openapi.json` を実行します。Python例では `schemathesis.openapi.from_url(...)` でスキーマを読み込み、`@schema.parametrize()` を付けたテスト内で `case.call_and_validate()` を呼び出します。いずれもREADME掲載の手順で、実行検証はしていません。

## 変更履歴

- 2026-12-27: 初回登録
