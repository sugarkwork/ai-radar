---
name: "Image Canvas"
genre: "image-gen"
url: "https://github.com/haelo-labs/image-canvas"
repo: "haelo-labs/image-canvas"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 35
commit_cadence: "daily"
commits_90d: 35
size_kb: 6276
archived: false
flags: ["unverified"]
risk_notes: "AI機能の利用にはGemini APIキーと有料プロジェクトが必要。README記載のGemini 4 NeonおよびNano Banana 3へのアクセス条件・料金は利用前に確認が必要。サンプルのローカル操作を含め、独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133041933216026959"]
fetched_at: "2026-12-26T05:36:26.860745+00:00"
---

# Image Canvas

## 出来ること

- READMEによると、ブラウザー上で画像生成、写真のレイヤー分割、レイヤーの移動・サイズ変更・並べ替え、自然言語またはブラシによる部分編集ができる。写真から推定した3Dシーン内で被写体を移動し、Reframeで視点を変更できる。サンプルではAPIキーなしで20オブジェクトを試せる。PNGまたは編集継続用のレイヤー付きZIPに書き出せる。AI処理を使う操作はGoogleに送信され課金対象となる場合がある一方、移動・サイズ変更・並べ替え・カメラ調整はローカル処理と説明されている。

## 目的・背景

- Haelō Labsによるオープンソースのブラウザー画像編集ツール。写真を編集可能なレイヤーに変換し、被写体を3D空間内で移動して構図を変更する用途を掲げている。

## 依存関係

- ローカル実行にはNode.js 22.18以降とnpmが必要。AI機能の利用にはGemini APIキーが必要で、READMEはGemini 4 NeonおよびNano Banana 3にアクセス可能な有料プロジェクトを指定している。

## 実行条件

- READMEの手順は公式リポジトリをcloneし、npm ci、npm run devを実行してローカルURLを開くもの。APIキーは信頼できるHTTPSサイトまたはlocalhostで接続する。キーはブラウザーからGoogleへ直接送られ、ページメモリー内に保持される。リロードでも接続は解除される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18以降とnpmを用意し、公式リポジトリをcloneして `npm ci`、`npm run dev` を実行する。表示されたローカルURLで **Try sample** を選ぶと、APIキーなしでサンプルを試せる。変更を残すにはタブを閉じる前にレイヤー付きZIPを保存する。AI機能を使う場合は、有料プロジェクトのGemini APIキーを接続する。

## 変更履歴

- 2026-12-26: 初回登録
