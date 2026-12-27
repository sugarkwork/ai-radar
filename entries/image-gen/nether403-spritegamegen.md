---
name: "SpriteGameGen"
genre: "image-gen"
url: "https://github.com/Nether403/SpriteGameGen"
repo: "Nether403/SpriteGameGen"
stars: 15
forks: 0
open_issues: 6
size_kb: 1152
language: "HTML"
created: "2026-07-21"
updated: "2026-10-22"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131962319164858623"]
fetched_at: "2026-12-27T04:51:23.516313+00:00"
---

# SpriteGameGen

## 出来ること

- テキストプロンプトと任意の参照画像からスプライトを生成し、名前付きアニメーションクリップを作成・編集できます。フレームのループ範囲や表示時間をプレビューでき、スプライトシート、アトラス、個別フレームZIP、Godot向けキャラクターバンドルを出力できます。READMEによると、サイドビューの歩行ではGeminiに8段階のポーズガイドを渡します。Azure、Vertex AI上のGemini、または別途運用するComfyUIサーバーを画像生成に利用できます。

## 目的・背景

- ローカルでキャラクターアニメーションを作成し、再利用可能なクリップとゲームエンジン向け出力にまとめる作業環境として説明されています。

## 依存関係

- バックエンドはFastAPIとPython 3.11以降、フロントエンドはReact、Vite、TypeScriptです。画像生成には設定済みのAzure OpenAI、Vertex AI上のGemini、または独立運用のComfyUIサーバーを利用できます。初回の背景除去時にはrembg用モデルをダウンロードするとREADMEにあります。

## 実行条件

- バックエンドは`cd backend`後に`uv sync --locked --extra dev`でセットアップし、`.env`を設定して起動します。フロントエンドは`cd frontend`後に`npm ci`、`npm run dev`で起動します。Gemini利用にはGoogle Cloudプロジェクトとサービスアカウント認証情報（またはgcloud ADC）が必要です。Azure利用にはエンドポイント、APIキー、デプロイ名の設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- バックエンドとフロントエンドをそれぞれREADME記載の手順で起動し、画面でスプライトの説明、描画方式、ゲームカメラ、方向を指定します。必要なら参照画像を添付し、AzureまたはGeminiなどのプロバイダーを選んで生成します。続けてアクションパックまたはカスタムモーションからクリップを作成し、ループ範囲と各フレームの表示時間を確認して、必要な形式でエクスポートします。

## 変更履歴

- 2026-12-27: 初回登録
