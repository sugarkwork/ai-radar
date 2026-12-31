---
name: "GroundsJS"
genre: "3d-motion"
url: "https://github.com/maxliebscher/GroundsJS"
repo: "maxliebscher/GroundsJS"
license: "Apache-2.0"
stars: 106
language: "JavaScript"
created: "2026-12-28"
updated: "2026-12-31"
forks: 13
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 76435
archived: false
flags: ["unverified"]
risk_notes: "READMEの抜粋はQuick startの途中で終わっており、WebGPU対応範囲や制約の詳細は確認できない。投稿にあるClipmap、距離設定、端末別の自動降格は、提示されたREADMEでは裏付けられていない。実用性能・再現性は独立確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138100260283265212"]
fetched_at: "2026-12-31T08:52:12.169278+00:00"
---

# GroundsJS

## 出来ること

- Three.js向けに58種類の地表を提供し、height、wetness、wear、footstepデータを扱う。READMEには雪・泥・砂などでのトラック例や、地表の高さ・法線・種類・濡れ具合をサンプリングする例がある。

## 目的・背景

- メッシュと転がるボールが同じ高さデータを使える地表ライブラリとして紹介されている。

## 依存関係

- README記載の導入条件はNode.jsとnpm。Three.js peer dependencyは`>=0.185.1 <0.189`。

## 実行条件

- READMEのQuick startはチェックアウト済みの環境で`npm install`、`npm run dev`を実行する。例はWebGLRendererを使用。WebGPUについては別節への案内があるが、提示されたREADME抜粋では詳細を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- チェックアウト先で`npm install`、続けて`npm run dev`を実行する。別のThree.jsプロジェクトでは`npm install ../GroundsJS`でローカルチェックアウトを導入し、`createGround`などをimportしてシーンに追加、描画ループ内で`ground.update(camera, seconds)`を呼ぶ例がREADMEに記載されている。

## 変更履歴

- 2026-12-31: 初回登録
