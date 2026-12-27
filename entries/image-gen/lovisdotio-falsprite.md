---
name: "FalSprite"
genre: "image-gen"
url: "https://github.com/lovisdotio/falsprite"
repo: "lovisdotio/falsprite"
license: "unknown"
stars: 221
language: "JavaScript"
created: "2026-02-26"
updated: "2026-02-26"
forks: 40
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2216
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIで取得したライセンス情報はunknown。READMEにはMITバッジとMITの記載があるため、実際の配布条件はLICENSEファイルを確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:35:50.657580+00:00"
---

# FalSprite

## 出来ること

- READMEでは、キャラクターの説明、グリッドサイズ、アニメーション動作を指定してスプライトシートを生成し、フレーム単位のプレビューやPNG・GIFのダウンロードができると説明されています。参照画像のアップロードにも対応すると記載されています。

## 目的・背景

- テキストプロンプトから、ゲーム向けのキャラクタースプライトシートとアニメーション素材を作るためのプロジェクトです。

## 依存関係

- README記載の構成はVanilla JavaScriptのフロントエンド、Node.jsの開発サーバーまたはVercelのサーバーレス関数です。画像生成にnano-banana-2、プロンプト書き換えにOpenRouter LLM（GPT-4o-mini via fal）、背景除去にBRIAを利用し、fal.ai APIキーが必要とされています。

## 実行条件

- READMEの起動手順は `npm install` の後に `npm run dev` を実行するものです。fal.ai APIキーが必要です。READMEはNode.jsを技術スタックとして挙げていますが、必要なNode.jsのバージョンは記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/lovisdotio/falsprite.git`、`cd falsprite`、`npm install`、`npm run dev`。fal.ai APIキーを用意して利用します。

## 変更履歴

- 2026-12-27: 初回登録
