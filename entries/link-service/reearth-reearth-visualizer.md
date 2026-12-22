---
name: "Re:Earth Visualizer"
genre: "link-service"
url: "https://github.com/reearth/reearth-visualizer"
repo: "reearth/reearth-visualizer"
license: "Apache-2.0"
stars: 495
forks: 72
open_issues: 14
size_kb: 68309
language: "TypeScript"
created: "2021-04-01"
updated: "2026-12-22"
archived: false
commits_30d: 42
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122336387034694005"]
fetched_at: "2026-12-22T02:41:29.540560+00:00"
---

# Re:Earth Visualizer

## 出来ること

- 公式READMEによると、Cesiumを使ったWebGISデータの表示、地図上での図形描画、条件に応じたレイヤーのスタイル変更、ページ単位のストーリーテリング、プラグインによる公開プロジェクトのインターフェース調整、プロジェクトの配布・埋め込み・カスタムURL共有に対応します。プラグインをマーケットプレイスに掲載できるとも説明されています。

## 目的・背景

- GISデータを地図上で可視化し、注釈やストーリーを加えて共有するためのWebGISプラットフォームです。

## 依存関係

- READMEの開発環境手順ではDocker、Yarn、Cesium Ionのアクセストークンを使用します。READMEの「Built with」にはReact、TypeScript、Go、GraphQL、MongoDB、WebAssembly（プラグイン実行）、OpenID Connectが挙げられています。

## 実行条件

- ローカル開発ではDockerが必要です。WindowsではWSLを使うようREADMEに記載されています。フロントエンド起動時は`.env`にAPI・プラグインのURL、Cesium Ionアクセストークン、認証プロバイダーの設定が必要です。READMEには対応OSとブラウザーの一覧もありますが、開発時の条件と利用時の対応環境は区別してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの開発手順は、リポジトリをcloneして`server`へ移動し、`make d-run`でバックエンド関連サービスを起動、初回のみ`make setup-dev`を実行します。続いて`web`で`.env`を作成して必要な変数を設定し、`yarn && yarn start`を実行します。WindowsではコマンドをWSL内で実行します。

## 変更履歴

- 2026-12-22: 初回登録
