---
name: "three-waterworks"
genre: "other"
url: "https://github.com/voyager-so/three-waterworks"
repo: "voyager-so/three-waterworks"
license: "Apache-2.0"
stars: 107
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-30"
forks: 10
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 108156
archived: false
flags: ["unverified"]
risk_notes: "READMEのM5 Max上の性能値は作者側のベンチマーク報告で、独立測定ではありません。README本文は途中で切れており、MIT / Apache-2.0の二重ライセンス表記とGitHub APIのApache-2.0表示の関係、および依存関係・実行条件の全容はこの入力だけでは確認できません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138455099072446963"]
fetched_at: "2026-12-31T07:44:26.126070+00:00"
---

# three-waterworks

## 出来ること

- Three.js向けのリアルタイム水体ライブラリです。公式READMEは、スペクトル波、さざ波、砕波、風に流される泡、沿岸の遡上と濡れた砂、浮力と航跡、水中の光と屈折、河川の急流・洪水・滝、粒子状の水などを機能として説明しています。海況と画質ティアを別々に選べるとしています。

## 目的・背景

- 海面から水中までの水表現をThree.jsのシーンに組み込む用途を掲げています。README掲載のベンチマーク報告では、Apple M5 Max上で28シーンを1080p High設定で計測し、GPUフレーム時間の95パーセンタイルが3.6〜14.9 msだったとしています。これはREADMEに記載された作者側の測定報告です。

## 依存関係

- READMEの導入例は `npm i three@0.188 three-waterworks` です。個別の依存関係一覧は提示されたREADME抜粋に含まれていません。

## 実行条件

- READMEはWebGPU対応ブラウザーをlocalhostまたはHTTPSで使うよう案内し、Three.js r188対応を掲げています。React Three Fiberの利用例についてはReact 19とFiber 9を条件として記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i three@0.188 three-waterworks` で導入します。
2. `three/webgpu` から初期化済みの `WebGPURenderer` を用意し、シーンとカメラを作成します。
3. `import { createOcean } from 'three-waterworks'` として `createOcean(scene)` を呼びます。
4. 毎フレーム `ocean.step(renderer, dt)` を呼んでから `renderer.render(scene, camera)` を実行します。シーンを離れる際は更新を止め、`ocean.dispose()` を呼ぶ例がREADMEにあります。

## 変更履歴

- 2026-12-31: 初回登録
