---
name: "BicMap"
genre: "other"
url: "https://github.com/Open-X-Humanoid/BICMap"
repo: "Open-X-Humanoid/BICMap"
license: "unknown"
stars: 105
language: "JavaScript"
created: "2026-06-29"
updated: "2026-12-22"
forks: 9
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 109518
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する機能・手順の独立した実用性や再現性は未確認。README上でライセンスはMITと記載されているが、取得済み資料にLICENSE本文はなく、リポジトリAPI上のライセンス情報もunknownのため、適用条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137852627082007018"]
fetched_at: "2027-01-01T11:47:04.811799+00:00"
---

# BicMap

## 出来ること

- READMEでは、MapLibre GL・Three.js・Turfを基盤とするWebGL地図レンダリングライブラリとして、屋内SLAM地図、屋外タイル地図・高精度地図、点群、3Dモデル、POI、描画編集、ロボットの位置追従、再定位、位置表示、経路計画・再生、タスク編成を挙げている。これらはREADMEの機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、ロボット向けの屋内外一体型GPU地図レンダリング・インタラクションを目的として説明している。GeoJSON、点群、ロボット姿勢などのデータをレイヤーやオーバーレイとして扱い、共通のbicMapインターフェースで可視化する構成としている。

## 依存関係

- READMEに記載された基盤・技術はMapLibre GL、Three.js、Turf.js、Vue 3、Vite、urdf-loader、Fabric.js、PCL.js。READMEはmaplibre-gl、three、@turf/turf、urdf-loaderをnpmパッケージに静的同梱すると説明している。

## 実行条件

- READMEの導入例はpnpmでnpmパッケージを追加し、JavaScriptから初期化する方法と、scriptタグ/CDNで読み込む方法。ローカル開発例はpnpm installとpnpm dev。OS、対応ブラウザー、必要なGPU条件は取得済みREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのnpm例: `pnpm add @x-humanoid-cloud/bic-map`。JavaScriptで `import bicMap from '@x-humanoid-cloud/bic-map'`、`await bicMap.init()` の後、`bicMap.createMap({ container: 'map', center: [116.397, 39.908], zoom: 16 })` を呼び出す。README掲載の手順であり、ここで実行・再現確認はしていない。

## 変更履歴

- 2027-01-01: 初回登録
