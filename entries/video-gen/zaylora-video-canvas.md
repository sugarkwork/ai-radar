---
name: "Kule 连镜"
genre: "video-gen"
url: "https://github.com/zaylora/video-canvas"
repo: "zaylora/video-canvas"
license: "MIT"
stars: 458
language: "TypeScript"
created: "2026-09-28"
updated: "2026-12-21"
forks: 135
open_issues: 95
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 98628
archived: false
flags: ["unverified"]
risk_notes: "READMEにはモデルの利用可否が管理画面で設定・有効化した内容に依存するとある。各モデルのAPI料金や必要なアカウント・キー・支払い条件はこのREADMEでは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2122305316293349667"]
fetched_at: "2026-12-21T22:48:36.436739+00:00"
---

# Kule 连镜

## 出来ること

- 公式READMEの説明では、脚本や小説を読み込んでストーリー概要と各話の脚本を作り、登場人物・場面・小道具を共有素材として管理し、ショットを動画化できる。商品画像・モデル画像・参考動画を使うマーケティングスタジオでは、商品訴求点や参考動画のショットを整理して脚本を作り、動画を生成する。無限キャンバスではテキスト・画像・動画・音声ノードを接続し、上流ノードの出力を下流生成の参照に使える。これらはREADMEに記載された機能説明で、独立した動作確認結果ではない。

## 目的・背景

- 公式READMEは、AI動画制作の障壁を下げ、アイデアを段階的に動画へ変換することを目的として掲げている。

## 依存関係

- セルフホスト時はDockerとCompose v2、curlが必要とREADMEに記載されている。生成に使えるモデルは、管理画面のチャンネルで設定・有効化したものに依存する。

## 実行条件

- README記載のDocker導入手順は、リポジトリをcloneせず、公式のdeploy.shをcurlで取得してbashで実行する方式。IPアドレスまたはドメイン経由でアクセスする場合は、対応するアドレスを--originに渡す必要があると説明されている。READMEは実行前にdeploy.shを読んで内容を確認するよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセルフホスト手順：1) Docker（Compose v2）とcurlを用意する。2) `curl -fsSL https://raw.githubusercontent.com/zaylora/video-canvas/master/scripts/deploy.sh | bash` を実行する。3) アプリで登録する。最初のアカウントがsuper adminになる。4) Admin console → Channelsでプロバイダープラグイン、Base URL、API keyを設定し、接続確認後に保存する。5) チャンネル配下でモデルを取得または作成し、検証して有効化する。なおREADMEはリモートスクリプトの実行前に内容を確認するよう求めている。

## 変更履歴

- 2026-12-22: 初回登録
