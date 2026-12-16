---
name: "SpriteBrew"
genre: "image-gen"
url: "https://github.com/GAlbanese09/spritebrew"
repo: "GAlbanese09/spritebrew"
license: "AGPL-3.0"
stars: 107
language: "TypeScript"
created: "2026-04-03"
updated: "2026-12-16"
forks: 10
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9330
archived: false
flags: ["unverified"]
risk_notes: "公開投稿はブラウザー上での利用、既存画像の見た目を保つアニメーション、書き出し形式としてUnity・Godot・GameMaker・RPG Maker向け対応を述べている。READMEでは、生成には無料アカウントとトークンが必要で、Unityは書き出しページのクイックセットアップとして説明されている。公開サービスでの利用条件や投稿記載の全機能・対応範囲は独立確認していない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/dextune/status/2121770156158222746"]
fetched_at: "2026-12-16T19:40:23.641414+00:00"
---

# SpriteBrew

## 出来ること

- 公式READMEによると、説明文から静止スプライトやアニメーション付きスプライトシートを生成でき、既存のピクセルキャラクターをアップロードして歩行・待機・攻撃などのアニメーションを作成できます。スプライトシートのグリッド分割またはスプライト検出による分割、フレーム編集、アニメーションプレビュー、背景を選んだ動作確認、ピクセル編集、リサイズ、書き出しに対応します。書き出し形式はTexturePacker JSON、Aseprite、GameMaker Strip、RPG Maker MV/MZ、Godot SpriteFrames、PNG連番、GIFです。Unity・Godot・GameMaker向けのクイックセットアップも記載されています。

## 目的・背景

- 作者は、友人がピクセルアートのゲームを制作する際、アニメーションの全フレームを手描きする手間を減らすためにSpriteBrewを始めたとREADMEで説明しています。

## 依存関係

- 公式README記載の技術構成はNext.js 16、React 19、Tailwind CSS 4、Zustand、PixiJS 8、Clerk、Retro Diffusion API、Cloudflare Queues/KV/D1/R2、Stripe、Resend、JSZip、gifencです。生成サービスは別の非公開サービスで、リポジトリには含まれません。

## 実行条件

- 開発時はNode.js/npm環境でリポジトリをcloneし、npm install後にREADME記載の環境変数を設定してnpm run devを実行します。ページの作業はnpm run devで行えますが、キュー・決済・ストレージを含めた一連の動作にはCloudflareのプレビュー環境が必要です。生成には別の非公開サービスを使用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの開発手順：`git clone https://github.com/GAlbanese09/spritebrew.git`、`cd spritebrew`、`npm install`。READMEに列挙されたClerk、Stripe、Retro Diffusion、Resendなどの環境変数を`.env.local`に設定し、`npm run dev`を実行します。エンドツーエンドのキュー・決済・ストレージ利用にはCloudflareプレビュー環境が必要です。

## 変更履歴

- 2026-12-16: 初回登録
