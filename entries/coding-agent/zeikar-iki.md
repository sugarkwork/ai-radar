---
name: "Iki"
genre: "coding-agent"
url: "https://github.com/zeikar/iki"
repo: "zeikar/iki"
license: "MIT"
stars: 155
language: "TypeScript"
created: "2026-06-04"
updated: "2026-12-28"
forks: 19
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 201318
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/nagi_aiwatch/status/2130978973090013587"]
fetched_at: "2026-12-28T01:48:10.961694+00:00"
---

# Iki

## 出来ること

- `.iki`ファイル形式の2DキャラクターをWebページ上で再生し、まばたき、視線移動、呼吸、髪の揺れなどのモーションを扱う。READMEでは、完成画像からレイヤーを作成して自動リギングする方法、画像とAIエージェントを使ってリギングする方法、文章からキャラクターを作る方法、既存のPNGレイヤーまたはPSDをブラウザー上でリギングする方法を案内しています。

## 目的・背景

- READMEでは、Live2DやInochi2Dの代替となる、AIエージェントが操作できる自動リギング機能とWebランタイムを備えたオープンな2Dキャラクター形式として紹介されています。作者はAI VTuber、AIコンパニオン、Webアプリ内アバターでの利用を想定しています。

## 依存関係

- READMEに記載された方法では、ブラウザーだけで既存レイヤーをリギングできます。AIを使う制作手順ではClaude CodeまたはCodex、あるいはMCPサーバーを実行できるエージェントが必要と記載されています。Webページへの組み込みは`@ikijs/engine`と`@ikijs/format`を使用します。

## 実行条件

- ランタイムはWebGL2が動作するブラウザーまたはElectronウィンドウで利用できるとREADMEに記載されています。ネイティブおよびUnityランタイムはないとされています。ローカルファイルから`.iki`をfetchする場合はフォルダーをサーブするか、CORSを許可する場所にホストする必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 自作ページでは`@ikijs/engine`から`IkiPlayer`と`IkiMotion`、`@ikijs/format`から`loadIkiModel`を読み込み、`.iki`のテキストをモデルとしてロードします。`IkiPlayer`にモデルを読み込み、`IkiMotion.update(now)`を`requestAnimationFrame`のループで呼び出して再生します。npmアプリでは`npm install @ikijs/engine @ikijs/format`を実行する例がREADMEにあります。

## 変更履歴

- 2026-12-28: 初回登録
