---
name: "Mixar"
genre: "3d-motion"
url: "https://github.com/Mixar-AI/mixar-app"
repo: "Mixar-AI/mixar-app"
license: "GPL-3.0"
stars: 675
language: "Python"
created: "2026-05-18"
updated: "2026-12-24"
forks: 107
open_issues: 13
commits_30d: 36
commit_cadence: "daily"
commits_90d: 100
size_kb: 353112
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象はMixar-AI/mixar-appだが、READMEのQuickstartはMixar-AI/mixar-texture-paintingをcloneしてそのディレクトリへ移動するよう指示しており、対象リポジトリ用の手順か確認できない。 READMEのQuickstartは対象リポジトリ（Mixar-AI/mixar-app）ではなく、mixar-texture-paintingをcloneするよう記載しています。対象リポジトリの手順として適用できるかは不明です。AI機能にはMixarアカウントとホスト型バックエンド接続が必要とREADMEに記載されています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133758902181511628"]
fetched_at: "2026-12-24T12:48:51.033872+00:00"
---

# Mixar

## 出来ること

- Blender 5.3を基盤とするデスクトップアプリ。READMEによると、Mixieエージェントがシーン上の複数段階の作業を計画・実行し、モデリング、テクスチャペイント、マテリアル設定、UV修正などを行います。レイヤー式ペイントはマスク、モディファイア、ベイク、UDIM、プロシージャルマテリアル、デカール、アセット書き出しに対応すると説明されています。テキストや画像からの3D生成、リトポロジー、自動UV展開、ムードボードからのシーン生成、アセット検索もREADME記載の機能です。独立した実機検証や性能測定の結果は示されていません。

## 目的・背景

- BlenderにAIチャットエージェント、レイヤー式テクスチャペイント、AI支援3D生成、専用エディタースペースを追加するカスタムフォークです。READMEによると、このリポジトリはデスクトップアプリ側のソースで、ホスト型AIバックエンドは別のクローズドソースサービスです。

## 依存関係

- ソースビルドではBlender 5.3のビルド要件に加え、Python 3.11以上とrsyncが必要とREADMEに記載されています。AI機能はMixarのホスト型バックエンドを利用します。チャットエージェントではOpenAI、Anthropicなどの独自APIキーを使うBYOKも記載されています。

## 実行条件

- READMEによると、AI機能の利用にはmixar.appのアカウントが必要で、アプリはブラウザーSSOで認証し、HTTPS/WebSocket経由でバックエンドに接続します。Blender機能、レイヤーペイント、ファイル入出力などの非AI部分はMixarアカウントなしで動作すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartは、`git clone --recursive https://github.com/Mixar-AI/mixar-texture-painting.git`、`cd mixar-texture-painting`、必要に応じて`make init`、`.env.example`から`.env`を作成・設定し、`make build`を実行する流れを示しています。ただし、clone先が対象リポジトリと異なるため、対象リポジトリ用の手順か確認できていません。

## 変更履歴

- 2026-12-24: 初回登録
