---
name: "Brick World"
genre: "3d-motion"
url: "https://github.com/StarKnightt/brick-world"
repo: "StarKnightt/brick-world"
license: "MIT"
language: "HTML"
created: "2026-12-07"
updated: "2026-12-08"
archived: false
stars: 10
forks: 6
open_issues: 0
size_kb: 11388
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131682979294642541"]
fetched_at: "2026-12-27T10:39:56.860026+00:00"
---

# Brick World

## 出来ること

- ブラウザーで、組み上がっていくレンガ風の街を車で走行したり、9種類のカメラツアーで鑑賞したりできます。READMEでは、約46,000個のパーツ、16軒の家、列車、車、船などを収録し、パーツや人物、音をコードで生成すると説明しています。

## 目的・背景

- READMEによると、three.jsとWebGPUで制作された卓上風の街の作品です。WebGPUに対応しない環境ではWebGL 2へフォールバックします。

## 依存関係

- READMEでは、配布される単体の`index.html`にthree.jsをバンドルしていると説明しています。ソースを変更して開発・ビルドする場合は`pnpm install`を実行します。

## 実行条件

- `index.html`をChromeまたはEdgeで開いて実行できます。README記載の描画経路はWebGPUまたはWebGL 2です。音声はブラウザーで最初にタップまたはキー入力するまで再生されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、`index.html`をChromeまたはEdgeで開きます。車はW/Sまたは上下キーで前進・後退、A/Dまたは左右キーで操舵します。Cキーでシネマティックツアー、Rキーで街を再構築できます。

## 変更履歴

- 2026-12-27: 初回登録
