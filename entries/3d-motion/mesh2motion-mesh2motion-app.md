---
name: "Mesh2Motion"
genre: "3d-motion"
url: "https://github.com/Mesh2Motion/mesh2motion-app"
repo: "Mesh2Motion/mesh2motion-app"
license: "unknown"
stars: 3876
language: "TypeScript"
created: "2023-12-07"
updated: "2026-11-29"
forks: 419
open_issues: 37
commits_30d: 32
commit_cadence: "daily"
commits_90d: 70
size_kb: 153966
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2128836737036329216"]
fetched_at: "2026-12-06T06:37:57.829452+00:00"
---

# Mesh2Motion

## 出来ること

- 公式READMEでは、3Dモデルを読み込み、スケルトンを割り当ててモデルに合わせて調整し、アニメーションを試して選択後にエクスポートするWebアプリとして説明されている。README記載の対応形式は、読み込み・出力ともGLB/GLTF。

## 目的・背景

- 作者は、MixamoのようなWebアプリに似た仕組みを、より柔軟にして異なるモデルやスケルトン形式を支援できるようにしたいと説明している。

## 依存関係

- ローカル実行にはNode.jsが必要。作者はNode.js 24を使用していると記載し、他のバージョンも動く可能性があるとしている。

## 実行条件

- ローカル実行にはNode.jsが必要。Docker実行にはDockerとDocker Composeが必要。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Webアプリの基本手順：1. GLB/GLTF形式の3Dモデルを読み込む。2. 使用するスケルトンの種類を選ぶ。3. スケルトンをモデルに合わせて調整し、必要なら結果を試す。4. アニメーションを試す。5. 使用するアニメーションを選び、GLB/GLTF形式でエクスポートする。ローカル起動はリポジトリのディレクトリで`npm install`、続けて`npm run dev`を実行する。

## 変更履歴

- 2026-12-06: 初回登録
