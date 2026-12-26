---
name: "banana-relight-card"
genre: "3d-motion"
url: "https://github.com/BlacksoilShi/banana-relight-card"
repo: "BlacksoilShi/banana-relight-card"
license: "MIT"
stars: 30
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-11"
forks: 4
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 14605
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132437948867989978"]
fetched_at: "2026-12-26T17:45:55.664064+00:00"
---

# banana-relight-card

## 出来ること

- 2×2 G-Buffer画像（RGB原画、深度、法線、マスク）を使い、WebGLの`<relight-card>`でカードの視差表示、照明調整、ホログラム風仕上げ、360°回転・裏返しを行う構成です。READMEは、単一HTMLへの埋め込み例と、素材画像を処理して各マップを出力するCLI例を掲載しています。見た目や性能に関する効果はリポジトリ作者の説明で、独立した実測結果ではありません。

## 目的・背景

- 作者は、2Dカード画像に深度を使った立体視差と再照明を加える用途として説明しています。READMEでは、従来のComfyUIノード構成と3Dエンジンを使う方法に対し、2×2 G-Buffer生成用プロンプト、画像処理スクリプト、WebGLコンポーネントの3要素で構成するとしています。

## 依存関係

- READMEによると、埋め込み用WebGLコンポーネントは外部依存なしで、Three.jsも不要です。CLI画像処理にはNode.js 20以上と`sharp`が必要で、ローカルのStudioは静的HTTPサーバーで配信する手順が示されています。

## 実行条件

- HTMLに`src/relight-card.js`を読み込み、`<relight-card>`に2×2画像のパスや各種属性を指定する例があります。CLIを使う場合は`npm install`後に`node scripts/process-gbuffer.mjs`を実行します。READMEはWebGL 1.0を使用すると記載しています。

対応言語: READMEはStudioの言語切替として中国語・英語・日本語を記載している。これはStudio UIについての記載であり、入力画像生成モデルの対応言語を示すものではない。（出典: https://github.com/BlacksoilShi/banana-relight-card）
日本語対応: Studio UIは日本語切替に対応するとREADMEに記載。Nano Banana 3へのプロンプト入力言語の対応範囲はREADMEの提示箇所では確認できない。（出典: https://github.com/BlacksoilShi/banana-relight-card）

## 最短手順

- 1. リポジトリの`src/relight-card.js`をHTMLから`type="module"`で読み込みます。
2. 2×2 G-Buffer画像を`<relight-card src="...">`に渡し、必要に応じて`foil-mode`、`depth`、`normal-scale`、`metallic`、`gyro`などを指定します。
3. 生の2×2画像を渡す場合は`auto-smooth`属性を付けます。画像を事前処理する場合は、README記載のNode.js CLIを使います。

## 変更履歴

- 2026-12-26: 初回登録
