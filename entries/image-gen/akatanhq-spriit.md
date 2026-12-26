---
name: "Spriite"
genre: "image-gen"
url: "https://github.com/AkatanHQ/spriit"
repo: "AkatanHQ/spriit"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 1048
archived: false
flags: ["unverified"]
risk_notes: "README本文の名称は「Spriite」、候補投稿の表記は「spriit」。機能の説明はREADMEに基づくもので、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132807906386907161"]
fetched_at: "2026-12-26T09:36:37.435225+00:00"
---

# Spriite

## 出来ること

- READMEによると、テキストまたは参照画像（スケッチ、写真、既存スプライト）からキャラクターのヒーロー画像を生成し、色パレット、正面・斜め・側面・背面のビュー、表情をまとめた2400×1600のPNGマスターシートとJSONマニフェストを作成する。任意でidle、walking、running、fighting、jumpingのアニメーションを生成し、ループGIFとPNGスプライトストリップを出力する。

## 目的・背景

- 単一のキャラクター説明から、動画・アニメーション・ゲームで使う一貫したキャラクター素材を作るためのCharacter Master Sheet API & Studio。画像生成はOpenRouter経由の画像モデルを利用するとREADMEに記載されている。

## 依存関係

- README記載の依存関係はNode.js 18以上、npm依存パッケージ、ライブ生成時のOpenRouter APIキー。APIキーなしでもdemo modeを利用できると説明されている。

## 実行条件

- ルート、web、sdkそれぞれでnpm installを実行し、.env.exampleを.envにコピーしてライブ生成用のOPENROUTER_API_KEYを設定する。npm run build:allとnpm startでStudioとREST APIを起動する手順がREADMEにある。開発時はnpm run devとnpm run dev:webを別々の端末で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSDK例では、SpriiteクライアントにOpenRouter APIキーを渡し、sheets.createへprompt、style、model、expressions、waitを指定してシートを作成する。参照画像はreference_imageとして渡せる。作成後、sheets.animateへactionsとframesを渡してアニメーションを生成する。

## 変更履歴

- 2026-12-26: 初回登録
