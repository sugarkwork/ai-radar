---
name: "影策（open-ai-canvas）"
genre: "video-gen"
url: "https://github.com/ddcat-ai/open-ai-canvas"
repo: "ddcat-ai/open-ai-canvas"
license: "unknown"
stars: 2394
language: "TypeScript"
created: "2026-07-22"
updated: "2026-12-27"
forks: 788
open_issues: 150
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 593888
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスが確認できず、リポジトリのライセンス表示もunknownです。利用・再配布条件は未確認です。READMEはプロジェクトが急速に開発中で、データ構造や外部インターフェースが変わる可能性があると記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124942810600136825"]
fetched_at: "2026-12-27T15:58:27.859133+00:00"
---

# 影策（open-ai-canvas）

## 出来ること

- READMEによると、脚本の分割、角色・道具・場景の管理、構造化された分鏡の作成、動画生成、タイムライン編集、字幕文字起こし、成片のサーバー側出力を一つの作業環境で扱えます。無限キャンバスでは画像・動画・テキスト・音声・世界エンジンのノードを参照でき、画像・動画・テキスト生成やAgent機能も記載されています。世界エンジンは3Dシーン、姿勢・アニメーション、カメラ移動、タイムラインを扱う機能として説明されています。これらはREADMEに記載された機能であり、独立した動作検証は行っていません。

## 目的・背景

- AI映像・短劇制作の工程を一つの作業台にまとめることを目的とするオープンソースプロジェクトです。READMEは、個人・ローカル環境または信頼できる環境での導入を想定し、未設定のまま公開ネットワーク上の複数人向けサービスとして使わないよう案内しています。

## 依存関係

- README記載のローカル起動要件は、フロントエンドとドキュメント用のBun、バックエンド用のGo 1.25です。Docker Composeはコンテナ開発時に必要とされています。アプリの生成機能では外部モデルチャネルを設定します。

## 実行条件

- READMEには、ホスト上でバックエンドを`go run ./cmd/server`、フロントエンドを`bun install --frozen-lockfile`および`bun run dev`で起動する手順があります。Docker Composeによる開発起動とローカルreleaseイメージのビルド・起動手順も記載されています。初回利用では管理者アカウントの登録とモデルチャネルの設定が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのホスト起動手順に従い、リポジトリを取得して作業ディレクトリを作成します。`backend`でデータ保存先などの環境変数を設定して`go run ./cmd/server`を実行し、別の端末で`web`に移動して`bun install --frozen-lockfile`と`bun run dev`を実行します。初回利用時に管理者アカウントを登録し、設定画面でモデルチャネルを構成します。READMEにはWindows PowerShell用スクリプトとDocker Composeの起動例もあります。

## 変更履歴

- 2026-12-27: 初回登録
