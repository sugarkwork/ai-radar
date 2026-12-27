---
name: "Layer Explode for Nano Banana 3"
genre: "3d-motion"
url: "https://github.com/paolotosolini/nano-banana-3-layer-explode"
repo: "paolotosolini/nano-banana-3-layer-explode"
license: "MIT"
stars: 62
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 7
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 16712
archived: false
flags: ["unverified"]
risk_notes: "READMEの所要時間や分解結果の品質は作者の説明で、独立した実測ではありません。結果の分割は実行ごとに変わり、小さな背景要素や地面の影が保持されない場合があるとREADMEに記載されています。利用には有料tierのGemini APIキーが必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131660331474710967"]
fetched_at: "2026-12-27T11:23:29.118676+00:00"
---

# Layer Explode for Nano Banana 3

## 出来ること

- 写真を背景と前景要素の透過レイヤーに分け、Three.jsの画面で前後に広げたり、奥行き・表示・順序を調整したりできます。写真の正面表示ではマウス、矢印キー、WASDまたは端末の傾きで視差を操作できます。2:1の正距円筒360°画像は入れ子の球として表示し、内側から見回すか、外側から層を確認できます。各レイヤーをフル解像度PNGとlayers.json入りのZIPとして出力できます。これらはREADMEに記載された機能です。

## 目的・背景

- 写真を奥行きのあるレイヤーとして見たり、配置を編集したりできるようにするアプリです。READMEでは、背景の補完と前景要素ごとの透過レイヤー生成にNano Banana 3を使う構成を説明しています。生成結果は実行ごとに異なる場合があり、小さな背景要素や地面の影が失われることがあると作者が記載しています。

## 依存関係

- README記載の構成要素はThree.js、Vite、TypeScript、Hono、sharpです。画像解析にテキストモデル、レイヤー生成にNano Banana 3を使い、Gemini APIを呼び出します。

## 実行条件

- Node.js 20以上と有料tierのGemini APIキーが必要です。READMEによるとfree-tierキーはこのモデルでは拒否されます。APIキーはローカルサーバー側に置き、ブラウザーには渡さない構成です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `npm install` を実行し、`.env.example` を `.env` にコピーして `GEMINI_API_KEY=` にキーを設定します。`npm start` でサーバーを起動し、表示されたローカルURLを開きます。JPEG、PNG、WebP画像を投入できます。HEICは先にJPEGへ書き出すようREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
