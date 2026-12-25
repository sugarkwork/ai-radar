---
name: "Terrabanana"
genre: "3d-motion"
url: "https://github.com/xikhar/terrabanana"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報で不明です。利用・再配布条件は確認できていません。 GitHub APIでライセンスを確認できていません。"
repo: "xikhar/terrabanana"
stars: 206
forks: 20
open_issues: 1
size_kb: 74224
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133415376314683645"]
fetched_at: "2026-12-25T10:13:24.418235+00:00"
---

# Terrabanana

## 出来ること

- レイアウトを塗り、Nano Banana 3で地形用マップを生成して3D表示します。地形を侵食処理し、6種類のタイル可能なPBR素材を適用できます。16-bit高さマップ（PNG、.r16）、ノーマルマップ、マスク、カラー、GLBメッシュ、スクリーンショットを出力できます。

## 目的・背景

- 固定色の凡例で描いたレイアウトから、地形マップを作成して3Dで探索するブラウザーアプリです。4つの同梱サンプルはAPIキーなしで開けます。

## 依存関係

- 生成処理はfalへの4回の呼び出しを使い、READMEには`google/nano-banana-3/edit`と`google/nano-banana-3/dense-perception`が記載されています。表示部分にはthree.jsが使われています。

## 実行条件

- `npm install`の後、`npm run dev`で開発サーバーを起動します。生成には利用者自身のfalキーが必要で、キーはブラウザーのlocal storageに保存されfalにのみ送信されるとREADMEにあります。ビルドは`npm run build`で静的サイトを`dist/`に生成します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install`を実行します。2. `npm run dev`を実行してアプリを開きます。3. 動作確認はサイドバーの4つのSamplesからサンプル地形を開きます。生成する場合はAdd fal keyでキーを設定し、レイアウトを塗ってGenerate terrainを押します。

## 変更履歴

- 2026-12-25: 初回登録
