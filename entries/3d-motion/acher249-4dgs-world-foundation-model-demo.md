---
name: "4DGS + World Foundation Model Demo"
genre: "3d-motion"
url: "https://github.com/acher249/4dgs-world-foundation-model-demo"
repo: "acher249/4dgs-world-foundation-model-demo"
license: "unknown"
stars: 11
language: "JavaScript"
created: "2026-06-08"
updated: "2026-06-16"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 69456
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立実測していない。Gracia Web SDKランタイムと同梱デモ素材にはソースコードのMITライセンスとは別の利用条件があるが、詳細条件は添付READMEでは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138945833408336222"]
fetched_at: "2027-01-02T08:36:43.827990+00:00"
---

# 4DGS + World Foundation Model Demo

## 出来ること

- READMEによると、Spark.jsで静的なWorld Foundation Model生成3DGSシーンを描画し、Gracia Web SDKでストリーミング4DGSパフォーマーを同じThree.jsシーンに表示する。実行時に世界の低解像度キューブマップを生成し、球面調和係数へ変換してGraciaのEnvLightingに渡すリライティング例を含む。世界の切り替えに合わせてパフォーマー、音声、操作、照明状態を連携する。

## 目的・背景

- World Foundation Model由来の静的3DGS環境を、時間変化する4D Gaussian Splattingの人物パフォーマンスの照明コンテキストとして使う統合デモ。READMEはリライティングを低周波の環境照明向けとし、完全なグローバルイルミネーションの再現を目的としていないと説明している。

## 依存関係

- README記載: Vite、Three.js、Spark.js、public/distに含まれるGracia Web SDKランタイム。Gracia再生にはWebGPU対応ブラウザー・デバイスとSharedArrayBufferが必要で、ページをcross-origin isolatedにする必要がある。

## 実行条件

- Node.js 20.19以上。READMEの手順は `npm install`、`npm run build`、`npm start`。本番環境でもCross-Origin-Opener-PolicyとCross-Origin-Embedder-Policyヘッダーが必要。Gracia再生の対応ブラウザー条件はREADMEに詳細な機種・バージョン一覧なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 設定例で各worldに `generateEnvironmentProbe: true` を指定する。`environmentProbeSize`（既定32）、`environmentProbePosition`（既定[0, 2, 0]）、`environmentProbeDirectionalScale`（例0.18）、`environmentProbeMaxDirectionalRatio`（例0.5）を必要に応じ調整する。実行時にCubeCameraとWebGLCubeRenderTargetでシーンを撮影し、Three.js LightProbeGeneratorが9個のRGB球面調和係数へ変換、調整した27値をGracia EnvLightingへ渡す。READMEには安定性に関わる `environmentProbeSettleFrames`、`environmentProbeCaptureAttempts`、`environmentProbeStabilityEpsilon` も調整可能とある。

## 変更履歴

- 2027-01-02: 初回登録
