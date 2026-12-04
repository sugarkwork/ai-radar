---
name: "RPGJS"
genre: "other"
url: "https://github.com/RSamaium/RPG-JS"
repo: "RSamaium/RPG-JS"
license: "MIT"
stars: 1721
language: "TypeScript"
created: "2011-04-10"
updated: "2026-11-27"
forks: 254
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 154829
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120048818838266102"]
fetched_at: "2026-11-27T18:14:06.036885+00:00"
---

# RPGJS

## 出来ること

- READMEによると、ブラウザー向けの2D RPGとMMORPGをTypeScriptで開発できます。マップ、イベント、会話、アイテム、スキル、戦闘、セーブ・ロード、GUI、マルチプレイヤー同期などを備え、単独プレイとMMORPGを同じコードで構成できます。

## 目的・背景

- ゲームの仕組みを一から作らず、ゲーム内容の開発に取り組めるフレームワークとして紹介されています。単独プレイからMMORPGへの切り替えはランタイム設定で行う設計と説明されています。

## 依存関係

- READMEのクイックスタートではNode.js/npmを使い、スタータープロジェクトを取得して`npm install`で依存関係を導入します。

## 実行条件

- README記載のクイックスタートは`npx degit rpgjs/starter#v5 my-rpg-game`、`cd my-rpg-game`、`npm install`、`npm run dev`の順です。READMEの例では開発サーバーが起動し、ブラウザー上でゲームを開きます。MMORPGモードの例は`RPG_TYPE=mmorpg npm run dev`です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
npx degit rpgjs/starter#v5 my-rpg-game
cd my-rpg-game
npm install
npm run dev
```
READMEでは、起動後に表示されたローカルURLを開く手順を案内しています。

## 変更履歴

- 2026-12-04: 初回登録
