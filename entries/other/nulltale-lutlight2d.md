---
name: "LutLight2D"
genre: "other"
url: "https://github.com/NullTale/LutLight2D"
flags: ["unverified"]
risk_notes: "元投稿の月光・深度マップ処理と、このリポジトリの機能との関係はREADMEでは確認できない。"
repo: "NullTale/LutLight2D"
stars: 456
forks: 28
open_issues: 2
size_kb: 373
language: "C#"
created: "2023-04-02"
updated: "2026-03-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:55:18.382986+00:00"
---

# LutLight2D

## 出来ること

- パレットの各色に陰影グラデーションを設定し、照明テクスチャの明るさに応じてLUTから置換色を選ぶ。補間による滑らかな遷移も作者が説明している。

## 目的・背景

- ピクセルアートのパレットを活かした陰影表現を作る。作者は2D・3Dでの芸術的な色置換にも応用できると説明している。

## 依存関係

- UnityのURP 2D RendererとShader Graphを使用する。

## 実行条件

- 作者はUnity 2021、2022でテストしたと記載。既定のシェーダーを使う場合はURP Assetの設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unity Package ManagerでGit URL https://github.com/NullTale/LutLight2D.git を指定する。URP Assetを設定し、LutLight2D Assetを作成する。パレット各色のグラデーションを設定し、自動反映されない場合はBakeを押す。

## 変更履歴

- 2026-12-25: 初回登録
