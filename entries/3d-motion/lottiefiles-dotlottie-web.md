---
name: "dotLottie Web"
genre: "3d-motion"
url: "https://github.com/LottieFiles/dotlottie-web"
flags: ["unverified"]
risk_notes: "WebGPUと音声機能は実験的。音声再生にはブラウザーの自動再生制限が適用される。"
repo: "LottieFiles/dotlottie-web"
stars: 982
forks: 67
open_issues: 14
size_kb: 176042
language: "TypeScript"
created: "2023-10-20"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 71
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/renproton/status/2121688664036303232"]
fetched_at: "2026-12-21T10:11:19.214817+00:00"
---

# dotLottie Web

## 出来ること

- LottieのJSONとdotLottieの.lottieをWebで再生する。テーマ変更、状態機械、マーカー、再生区間、音声をサポートするとREADMEは説明している。Canvas2D、WebGL2、実験的なWebGPUを選択できる。

## 目的・背景

- Webアプリにベクターアニメーションを組み込み、再生や対話を制御するための公式LottieFilesプレイヤー。RustとWASMを使用し、描画にはThorVGを利用する。

## 依存関係

- Vanilla JSでは@lottiefiles/dotlottie-webを使用する。React、Vue、Svelte、Solid、Web Component向けの個別パッケージも提供される。

## 実行条件

- WebブラウザーのcanvasとWASMを利用する。READMEはNode.js 18+をサポート対象としている。Worker描画にはOffscreenCanvasを使用し、WorkerのメソッドはPromiseを返す。音声はユーザー操作から再生を開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install @lottiefiles/dotlottie-web を実行する。
2. HTMLに <canvas id="canvas"></canvas> を配置する。
3. 次のJavaScriptを追加し、srcを実際のアニメーションURLに置き換える。
```js
import { DotLottie } from '@lottiefiles/dotlottie-web';
const player = new DotLottie({
  canvas: document.getElementById('canvas'),
  src: 'https://your-animation-url.lottie',
  autoplay: true,
  loop: true,
});
```

## 変更履歴

- 2026-12-22: 初回登録
