---
name: "Diffusers.js"
genre: "image-gen"
url: "https://github.com/zhu-j-faceonlive/diffusers.js"
repo: "zhu-j-faceonlive/diffusers.js"
license: "Apache-2.0"
stars: 152
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 8264
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はモデルの初回ダウンロード容量を約3.4 GB〜13 GBとしていますが、READMEの一覧は3.6 GB〜13.1 GBです。本文はREADMEの一覧値に訂正しました。 投稿の初回ダウンロード容量「約3.4 GB〜13 GB」はREADMEのモデル一覧と一致しません。README記載は3.6 GB〜13.1 GBです。容量はモデルごとに異なるため、本文ではREADMEの値を採用しました。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135184968787832832"]
fetched_at: "2026-12-22T03:45:47.429218+00:00"
---

# Diffusers.js

## 出来ること

- READMEはWebGPUを使い、ブラウザー内で画像生成、画像編集、アップスケール、動画生成、音楽生成を行うライブラリとして紹介しています。READMEの説明では、モデルの重みはHugging Face Hubから取得してブラウザーにキャッシュし、推論を利用者の端末で実行します。これらはREADMEの記載であり、独立した動作確認ではありません。

## 目的・背景

- READMEによると、このプロジェクトはDiffusers.jsのcommunity fork / unofficial版です。静的ページで利用者の端末上のGPUを使い、サーバー側の推論環境を用意せずに生成機能を組み込むことを目指しています。

## 依存関係

- READMEの例では、CDNからESMモジュールを読み込む方法と、npmで`@huggingface/diffusers@preview`をインストールしてバンドラーで使う方法が示されています。モデルの重みはHugging Face Hubから取得するとREADMEに記載されています。

## 実行条件

- READMEのクイックスタートはlocalhostまたはHTTPSでページを配信し、ChromeまたはEdgeで開く手順です。モデルごとのダウンロード容量はREADMEの一覧で3.6 GB〜13.1 GBです。モデルごとにライセンスが異なり、非商用やゲート付きのものも記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの単一HTML例に従い、`@huggingface/diffusers`のESMモジュールから`DiffusionPipeline`を読み込みます。モデルIDを指定して`DiffusionPipeline.checkAvailability(model)`で利用可否を確認し、`DiffusionPipeline.from_pretrained(model)`でパイプラインをロードします。その後、`pipe({ prompt, height, width, num_inference_steps })`を呼び、返された画像を表示します。READMEはこのHTMLをlocalhostまたはHTTPSで配信するよう案内しています。

## 変更履歴

- 2026-12-22: 初回登録
