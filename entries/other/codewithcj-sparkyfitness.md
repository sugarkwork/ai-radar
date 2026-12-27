---
name: "SparkyFitness"
genre: "other"
url: "https://github.com/CodeWithCJ/SparkyFitness"
repo: "CodeWithCJ/SparkyFitness"
license: "unknown"
stars: 7616
language: "TypeScript"
created: "2025-06-21"
updated: "2026-12-27"
forks: 565
open_issues: 149
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 310890
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは非商用で、商用利用には許可が必要とREADMEに記載。投稿文の「強制サブスクリプションなし」や各機能の実用性は、READMEの記述を独立に確認したものではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131724455177261074"]
fetched_at: "2026-12-27T09:35:14.031084+00:00"
---

# SparkyFitness

## 出来ること

- 栄養、運動、水分、睡眠、断食、気分、身体測定の記録と、目標設定、日々のチェックイン、グラフ・レポート、複数プロフィールを備えるとREADMEに記載。Apple Health、Google Health Connect、Garmin Connect、Fitbitなどの連携も列挙されている。一部の連携はREADME上で未テストまたは実験的と明記。任意のSparkyAI機能として、チャットによる記録や食事画像のログ作成を説明している。

## 目的・背景

- READMEは、第三者サービスに依存せず、利用者が管理するインフラに健康データを保存するセルフホスト型のフィットネス記録プラットフォームと説明している。比較表やプライバシー上の利点はプロジェクト自身の主張であり、独立検証ではない。

## 依存関係

- READMEの構成説明ではバックエンドサーバー（APIとデータ保存）、Webフロントエンド、iOS・Androidのネイティブアプリ、Apple Watch・Wear OSのコンパニオンアプリから成る。セルフホスト手順はDocker Composeを使う。詳細な依存パッケージはこのREADME抜粋から確認できない。

## 実行条件

- READMEはセルフホスト版についてDocker Composeで起動する手順を案内している。具体的なOS、Dockerの最低バージョン、必要資源はこの抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセルフホスト手順は、作業用フォルダーを作成し、公式リポジトリの `docker/docker-compose.prod.yml` を `docker-compose.yml` として取得し、`.env` を設定する流れ。READMEはブラウザー上の環境変数生成ツールまたは最小テンプレートを案内している。ここではコマンドを実行していない。

## 変更履歴

- 2026-12-27: 初回登録
