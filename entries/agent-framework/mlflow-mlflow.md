---
name: "MLflow"
genre: "agent-framework"
url: "https://github.com/mlflow/mlflow"
repo: "mlflow/mlflow"
stars: 30062
forks: 6830
open_issues: 1308
size_kb: 1542337
language: "Python"
created: "2018-06-05"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2136124782240231642"]
fetched_at: "2026-12-24T22:14:13.818646+00:00"
---

# MLflow

## 出来ること

- LLMアプリやエージェントのトレース記録・監視、評価、プロンプトの管理と最適化、AI Gatewayによるモデルアクセス管理に対応するとREADMEに記載されています。機械学習向けには、実験追跡、モデル評価、モデルレジストリ、デプロイ機能も案内されています。これらの機能・効果はREADMEの説明に基づき、独立した動作確認はしていません。

## 目的・背景

- AIアプリケーションや機械学習モデルの開発・運用を支援するオープンソースのプラットフォームとして紹介されています。READMEは、トレース、評価、監視、プロンプト最適化、モデルやデータへのアクセス管理を主な用途として挙げています。

## 依存関係

- READMEの最短例では、MLflowサーバーを起動し、Pythonコードで`mlflow`と`openai`を使っています。記載された例では`mlflow.openai.autolog()`を設定し、OpenAIクライアントからResponses APIを呼び出します。READMEは他のプロバイダーやフレームワークとの連携も説明していますが、個々の連携に必要な依存関係はこの資料だけでは特定できません。

## 実行条件

- READMEの例では、`uvx mlflow server`でサーバーを起動します。Python SDKを使う例と、Python・TypeScript/JavaScript・Javaなどの言語に対応するというREADME上の説明があります。サーバーの詳細なシステム要件や各連携機能のバージョン条件は、このREADME抜粋には記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある手動の最短例は、(1) `uvx mlflow server`でMLflowサーバーを起動、(2) Pythonコードで`mlflow.set_tracking_uri(...)`と`mlflow.openai.autolog()`を設定、(3) OpenAIクライアントからモデルを呼び出して、MLflow UIでトレースやメトリクスを確認、の順です。READMEにはセットアップウィザードを使う方法も掲載されていますが、ここでは掲載された手順の記述として紹介しています。

## 変更履歴

- 2026-12-24: 初回登録
