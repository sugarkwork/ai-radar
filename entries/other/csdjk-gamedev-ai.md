---
name: "GameDev-AI"
genre: "other"
url: "https://github.com/csdjk/GameDev-AI"
repo: "csdjk/GameDev-AI"
license: "MIT"
stars: 25
language: "TypeScript"
created: "2026-12-06"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 86
commit_cadence: "daily"
commits_90d: 86
size_kb: 833190
archived: false
flags: ["unverified"]
risk_notes: "READMEはNode.js 22.12以降をリプレイキット実行条件、Node.js 24をギャラリーのローカル実行条件として記載。各デモの個別依存関係、収録素材の個別ライセンス条件、および投稿にある「2.5Dのミニレーシング」用途との対応は、このREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2135933230071050402"]
fetched_at: "2026-12-24T10:28:27.944092+00:00"
---

# GameDev-AI

## 出来ること

- シェーダー、視覚効果、ツール、エンジンプラグインのデモ集。ブラウザーで効果を試し、パラメーターを調整できる。画像をテクスチャとして差し替え、GLB、GLTF、FBX、OBJの静的メッシュをプレビューに読み込める。元のマテリアルとスケルトンアニメーションは適用されない。効果ごとのソースとSkillへのリンクも掲載されている。

## 目的・背景

- コミュニティのインタラクティブなシェーダー、視覚効果、ツール、エンジンプラグインを集め、ブラウザーで試した設定やソースをプロジェクトで利用できるようにすることをREADMEで説明している。

## 依存関係

- ギャラリーのローカル実行はNode.js 24、リプレイキットはNode.js 22.12以降。各デモの個別依存関係はREADMEに記載なし。

## 実行条件

- ギャラリーは `npm ci` の後に `npm run dev` を実行し、ターミナルに表示されるURLを開く。リプレイキットは展開後に `npm ci`、`npm start` を実行する。GLTFで外部BINファイルを使う場合は一緒に選択する。静的メッシュの読み込み上限は64 MiB、30万頂点、50万三角形で、Draco圧縮GLTFには非対応。

対応言語: READMEは英語、中国語（簡体字・繁体字）、日本語、韓国語、フランス語、ドイツ語、スペイン語の各READMEを案内している。製品機能の入力・出力対応言語については記載なし。（出典: https://github.com/csdjk/GameDev-AI）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ギャラリーで技法を検索するかシーンを説明してデモを開き、パラメーターを調整する。必要ならテクスチャ行へ画像をドロップするかアップロードボタンを使う。メッシュを試す場合は対応形式の静的モデルをビューポートへドロップする。ローカル実行はNode.js 24で `npm ci`、`npm run dev`。

## 変更履歴

- 2026-12-24: 初回登録
