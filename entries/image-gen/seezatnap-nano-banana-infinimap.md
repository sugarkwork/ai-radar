---
name: "Nano Banana Infinimap"
genre: "image-gen"
url: "https://github.com/seezatnap/nano-banana-infinimap"
repo: "seezatnap/nano-banana-infinimap"
license: "MIT"
stars: 614
language: "TypeScript"
created: "2025-09-06"
updated: "2025-09-10"
forks: 92
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 83
archived: false
flags: ["unverified"]
risk_notes: "READMEは実験的ソフトウェアと明記し、空画像や位置ずれが起きること、再生成が必要な場合があると作者が説明している。生成品質、費用、現在のGemini API利用条件は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:35:41.025052+00:00"
---

# Nano Banana Infinimap

## 出来ること

- READMEによると、Leafletベースの操作画面でマップを移動・拡大し、GoogleのNano Bananaモデルでタイル画像を生成する実験用アプリ。隣接タイルを考慮した生成と、既存タイルとのブレンドを使って連続したマップを作る構成で、生成タイルの再生成・編集・削除にも対応すると説明されている。

## 目的・背景

- 作者は、Nano Bananaの画像補完の一貫性を試す実験として制作したと説明している。画像をタイルに分け、3×3のタイル範囲をモデル入力に使い、既存タイルがある位置では生成画像をブレンドして差を処理する設計。作者は背景にチェッカーマットを使う方法について、空白部分の補完に役立つ一方で常に正確ではなく、再生成が必要な場合があると述べている。これらはREADMEに記載された作者の説明で、独立した性能検証ではない。

## 依存関係

- README記載の前提条件はNode.js 18以上、Yarn、Gemini APIにアクセスできるGoogle Cloud Platformアカウント。

## 実行条件

- リポジトリを取得して`yarn`で依存関係を導入し、`.env.local.example`を`.env.local`にコピーして`GEMINI_API_KEY`を設定する。`yarn dev`で開発サーバーを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順でリポジトリを取得し、`yarn`を実行する。
2. `.env.local.example`を`.env.local`にコピーし、Gemini APIキーを設定する。
3. `yarn dev`で起動する。
4. マップを最大ズーム（README記載ではlevel 8）まで拡大し、プロンプトを入力して空のタイルを選び生成する。隣接タイルを追加し、必要なら生成結果を再生成・編集・削除する。

## 変更履歴

- 2026-12-27: 初回登録
