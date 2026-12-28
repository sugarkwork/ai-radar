---
name: "KOMOREBI"
genre: "other"
url: "https://github.com/Leonxlnx/komorebi"
repo: "Leonxlnx/komorebi"
license: "MIT"
stars: 50
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-23"
forks: 9
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3737
archived: false
flags: ["unverified"]
risk_notes: "READMEは、ゲーム内の見た目や動作について作者が記述した内容。記載された性能値は作者の測定報告で、独立実測ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/nagi_aiwatch/status/2137162631408689374"]
fetched_at: "2026-12-28T01:30:19.630457+00:00"
---

# KOMOREBI

## 出来ること

- 日本の森を走るブラウザ向けドライビングゲーム。フリードライブ、自己ゴーストとのタイムトライアル、ドリフト採点、ガレージ、フォトモードがある。3つのルート、6種類の天候と光、隠された石灯籠12個を収録するとREADMEにある。

## 目的・背景

- READMEでは、木漏れ日を意味する「Komorebi」を題材に、日本の森を舞台にしたフォトリアルなドライビングゲームとして紹介している。作者によると、メッシュ、テクスチャ、シェーダー、サウンドはコードで制作し、ダウンロードしたモデル・画像・音声は使っていない。

## 依存関係

- READMEはthree.jsをWebGL 2の基盤、esbuildをビルドに使用すると記載。これら以外はゲーム向けに制作したとしている。

## 実行条件

- 配布版はリリースからKOMOREBI.htmlをダウンロードして開く単一ファイル形式で、サーバーやネットワーク接続は不要とREADMEに記載。WebGL 2対応の現行Chrome、EdgeまたはFirefoxが必要で、実GPUがあるとよいとしている。ゲームパッドとタッチ操作にも対応。UIは英語で、設定にドイツ語がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プレイするには、GitHubの最新リリースからKOMOREBI.htmlを取得してダブルクリックで開く。操作はWASDまたは矢印キーで運転、Spaceでハンドブレーキ、Cでカメラ切替、Rで道路へ戻る、Lでライト、Fでフォトモード、Hで表示の切替、Escで一時停止。ソースからビルドする場合はNode.js 20以降でnpm install後、npm run buildを実行するとKOMOREBI.htmlを生成する。

## 変更履歴

- 2026-12-28: 初回登録
