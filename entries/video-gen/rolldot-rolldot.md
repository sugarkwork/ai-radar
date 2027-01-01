---
name: "Rolldot"
genre: "video-gen"
url: "https://github.com/rolldot/rolldot"
repo: "rolldot/rolldot"
license: "MIT"
stars: 29
language: "TypeScript"
created: "2026-12-27"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 11257
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/stretchcloud/status/2138589019080646784"]
fetched_at: "2027-01-01T11:42:04.107346+00:00"
---

# Rolldot

## 出来ること

- READMEによると、Remotion用Reactコンポーネントで製品紹介動画、製品デモ、リリース動画を構成できる。カメラ移動、ターミナル表示、ダッシュボード、スマートフォンのモックアップ、トランジション、ロゴ演出など89コンポーネントを掲載。ブラウザーで編集してMP4を書き出せる動画テンプレートも9件ある。

## 目的・背景

- 製品のインターフェースや機能を動きのある動画で紹介するためのコンポーネントとテンプレートを提供する。READMEでは、コンポーネントのソースを利用者のプロジェクトに追加して編集する方式を説明している。

## 依存関係

- READMEに記載された構成はRemotion 4、React、shadcn CLI。テンプレートのReactプロジェクトをレンダリングする手順ではnpm installとnpm run renderを案内している。

## 実行条件

- README記載の導入方法は、Remotionプロジェクトのcomponents.jsonにRolldotレジストリを登録し、npx shadcn@latest add @rolldot/camera-moveを実行するもの。既存プロジェクトではcomponents/rolldotとlib/rolldotから必要なファイルをコピーする方法もある。テンプレートはブラウザー編集とMP4書き出し、またはReactプロジェクトをダウンロードしてレンダリングできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Remotionプロジェクトのcomponents.jsonに「@rolldot」のレジストリURLを追加し、npx shadcn@latest add @rolldot/camera-moveを実行する。READMEは新規プロジェクトから初回レンダリングまでの詳細をインストールガイドに案内している。

## 変更履歴

- 2027-01-01: 初回登録
