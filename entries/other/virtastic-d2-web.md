---
name: "OpenD2 (d2-web)"
genre: "other"
url: "https://github.com/Virtastic/d2-web"
flags: ["unverified"]
risk_notes: "READMEによると、realmをホストしてゲームファイルを提供する場合、シングルプレイヤーのキャラクターもサーバーに保存される。元投稿の「セーブはそのPCのブラウザー保存領域」という記述は利用形態を限定して読む必要がある。全5 Actの通しプレイは未確認とREADMEに記載。弱いGPUやスマートフォンも十分にテストされていない。"
repo: "Virtastic/d2-web"
stars: 103
forks: 18
open_issues: 0
size_kb: 37568
language: "C++"
created: "2026-10-29"
updated: "2026-12-31"
archived: false
license: "AGPL-3.0"
commits_30d: 19
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126186761890021450"]
fetched_at: "2027-01-01T04:40:54.108607+00:00"
---

# OpenD2 (d2-web)

## 出来ること

- Diablo II: Lord of Destruction 1.14dをブラウザーで動かすC++製のWebAssembly実装。READMEは、7クラスのプレイ、シングルプレイまたはrealmでのプレイ、サウンド、音楽、セーブ、ウィンドウに合わせたワイド表示を説明している。描画拡張や追加ゲーム設定も記載されている。

## 目的・背景

- 自分が所有するDiablo IIとLord of Destructionのゲームデータを使い、ブラウザーからプレイするプロジェクト。リポジトリにはゲーム本体のデータもBlizzardのプログラムも含まれない。READMEは全5 Actの通しプレイがまだ確認されていないとしている。

## 依存関係

- プレイにはDiablo II本体とLord of Destructionの`.mpq`ファイルが必要。Diablo II: Resurrectedのファイルは利用できない。ブラウザー実行にはWebGPU対応ブラウザーが必要。ビルドにはDockerとNode.js 22以降が必要とREADMEに記載。

## 実行条件

- READMEが挙げるプレイ環境は、WebGPUが有効なデスクトップ向けの現行Chrome、EdgeなどのChromiumブラウザー、またはWebGPUが有効な現行Firefox。公開プレイページでは任意のパッチレベルのゲームファイルを利用でき、サーバーが1.14dパッチを供給すると説明されている。ホストまたはビルドには1.14d適用済みのコピーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビルドする場合は、README記載のDocker経由でCMakeを実行し、`d2_modern`をビルドする。その後、`node web/serve.mjs --mpq /path/to/your/mpq-folder`で起動する。プレイには自分のゲームデータをブラウザー上で選択する。

## 変更履歴

- 2027-01-01: 初回登録
