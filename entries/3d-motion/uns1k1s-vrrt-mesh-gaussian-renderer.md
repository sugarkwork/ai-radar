---
name: "VRRT Mesh Gaussian Renderer"
genre: "3d-motion"
url: "https://github.com/uns1k1s/VRRT-Mesh-Gaussian-Renderer"
repo: "uns1k1s/VRRT-Mesh-Gaussian-Renderer"
license: "MIT"
stars: 8
language: "C++"
created: "2026-12-18"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 52757
archived: false
flags: ["unverified"]
risk_notes: "README reports performance measurements on a GeForce RTX 5080 under specified settings; these are author-reported results, not independently verified. Bistro and Sponza demos use prepared scenes; the README identifies downloadable packages for Hybrid Garden."
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2135873099073552750"]
fetched_at: "2026-12-24T09:49:23.065664+00:00"
---

# VRRT Mesh Gaussian Renderer

## 出来ること

- Windows x64向けのDirectX 12レンダラー。三角形メッシュと、リライティング可能なGaussianを組み合わせたハイブリッドシーンを描画し、単体の3D Gaussian Splattingビューアーも備える。READMEによると、VRRTでピクセルごとにレイ予算を配分し、レイ方向ごとに処理をまとめる。リライティング可能なモデルはGaussianとレイ問い合わせ用の三角形プロキシを対にし、同じオブジェクト変換に従わせる。メッシュとマテリアルGaussianは影や反射に寄与できる。

## 目的・背景

- 可変レートのレイサンプリングを使い、メッシュおよびリライティング可能なGaussianを含むハイブリッドシーンを描画するプロジェクト。READMEは、鏡面・光沢面の反射ノイズ低減や、条件を満たす間接光経路でのSHARC利用、可変サンプル数をNRD連携へ渡す実装も説明している。これらの効果と性能値はREADMEに記載された作者側の説明・測定であり、独立検証はしていない。

## 依存関係

- READMEのビルドガイドにWindowsの前提条件、SDK設定、依存関係の説明がある。提示されたREADME本文だけでは個別の必須SDK・依存パッケージ一覧を確定できない。

## 実行条件

- README記載のQuick startはWindows x64とDXR対応GPUが必要。ビルドツールを設定した後、プロジェクトフォルダーで .\build.bat を実行し、続けて .\out\Release\FastVRRT.exe を起動する。標準メッシュデモはシーンのダウンロードなしで実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Windows x64でDXR対応GPUとビルドツールを用意する。2. READMEのDependenciesガイドに従ってビルドツールを設定する。3. プロジェクトフォルダーから `.uild.bat` を実行する。4. `.
\out\Release\FastVRRT.exe` を起動する。ハイブリッドGardenシーンは `.
\out\Release\FastVRRT.exe --scene hybrid-garden` で開ける。

## 変更履歴

- 2026-12-24: 初回登録
