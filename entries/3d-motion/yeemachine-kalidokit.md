---
name: "KalidoKit"
genre: "3d-motion"
url: "https://github.com/yeemachine/kalidokit"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はリアルタイムの顔・身体追跡と紹介するが、READMEでは検出済みランドマークを処理するソルバーと説明している。 READMEは公式に非推奨と明記。元投稿の「real-time face and body tracking」に対し、実際は外部モデルの検出結果を変換するライブラリ。脚の計算はREADMEで作業中とされる。"
repo: "yeemachine/kalidokit"
stars: 5752
forks: 722
open_issues: 31
size_kb: 18874
language: "TypeScript"
created: "2021-10-08"
updated: "2025-08-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135675028217938007"]
fetched_at: "2026-12-23T10:24:20.836751+00:00"
---

# KalidoKit

## 出来ること

- MediaPipe/TensorFlow.js系モデルのランドマークを受け取り、顔のブレンドシェイプや関節の回転を計算する。READMEではVRMとLive2Dのリグ用途を紹介している。

## 目的・背景

- 作者はKalidoFaceなどのアバターアプリ向けに設計したと説明している。現在は非推奨で、MediaPipeへの直接統合を案内している。

## 依存関係

- 入力には対応するランドマーク検出モデルの出力が必要。READMEのVRM例はMediaPipe Holistic、Three.js、Three-VRMを使用する。Live2D例はFaceMesh、Pixi.js、pixi-live2d-displayを使用する。

## 実行条件

- JavaScriptライブラリ。単独の完成アプリではない。ローカルデモの開発サーバーはREADMEによるとlocalhost:3000、Live2Dはlocalhost:3000/live2d/。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するプロジェクトで `npm install kalidokit` を実行し、`import { Face, Pose, Hand } from "kalidokit";` で読み込む。検出結果を `Face.solve(facelandmarkArray)`、`Pose.solve(poseWorld3DArray, poseLandmarkArray)`、`Hand.solve(handLandmarkArray, "Right")` に渡す。ローカルのサンプルはリポジトリを複製後、`npm install`、`npm run test` の順に実行する。

## 変更履歴

- 2026-12-23: 初回登録
