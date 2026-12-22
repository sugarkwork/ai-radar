---
name: "Free NewAPI"
genre: "model-serving"
url: "https://github.com/kirito8/free-newapi"
repo: "kirito8/free-newapi"
license: "MIT"
language: "unknown"
created: "2026-09-04"
updated: "2026-12-22"
forks: 30
open_issues: 9
archived: false
flags: ["unverified"]
risk_notes: "READMEは掲載先の無料枠・価格・可用性が変動すると明記しています。コミュニティ中継先には情報漏えい、サービス停止、品質低下のリスクがあるとして、個人情報・顧客データ・機密情報を送らないよう注意しています。各サービスの現時点での条件や記載内容の実用性は個別に確認が必要です。"
stars: 477
size_kb: 297
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/beautysheep1/status/2135044624842682838"]
fetched_at: "2026-12-22T02:34:49.643612+00:00"
---

# Free NewAPI

## 出来ること

- 無料・公益のAIモデルAPI中継先、公式無料枠プラットフォーム、オープンソースの集約・自前中継ツールを一覧しています。OpenAI互換形式の接続例と、New-APIのDocker起動例も掲載されています。

## 目的・背景

- 第三者の中継サービスに依存せず自分で中継先を用意する選択肢や、無料枠のあるサービスを探すための一覧としてREADMEが説明しています。掲載サービスの条件・可用性は変化しうるとREADMEに記載されています。

## 依存関係

- READMEの接続例はPythonのOpenAIクライアントを使用し、Docker例はNew-APIイメージを起動します。各サービス固有の設定・依存関係は一覧だけでは確認できません。

## 実行条件

- OpenAI互換接続例では、接続先のbase_url、APIキー、モデル名が必要です。New-APIの掲載例ではDockerを使い、コンテナの3000番ポートを公開してデータ用ディレクトリをマウントします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、利用するサービスのbase_url・APIキー・モデル名を確認してOpenAIクライアントへ設定し、chat completionを呼び出します。自前中継の例ではREADME掲載のDockerコマンドでNew-APIを起動します。

## 変更履歴

- 2026-12-22: 初回登録
