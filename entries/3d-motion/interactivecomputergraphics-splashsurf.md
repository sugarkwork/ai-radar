---
name: "splashsurf"
genre: "3d-motion"
url: "https://github.com/InteractiveComputerGraphics/splashsurf"
repo: "InteractiveComputerGraphics/splashsurf"
license: "MIT"
stars: 322
language: "Rust"
created: "2020-03-12"
updated: "2026-12-22"
forks: 29
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 64510
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/kenonews/status/2135905576534126624"]
fetched_at: "2026-12-24T05:12:17.763635+00:00"
---

# splashsurf

## 出来ること

- SPH流体シミュレーションの粒子位置から、marching cubes方式で流体表面の閉じた三角形メッシュを再構成するCLIです。表面法線の計算、粒子上のスカラー・ベクトル属性の表面への補間、重み付きLaplacian平滑化にも対応するとREADMEにあります。Rustライブラリ、Pythonバインディング、オンザフライ再構成用のBlenderアドオンも案内されています。

## 目的・背景

- 粒子をそのまま描画したときに流体が粒の集まりのように見える問題に対し、表面メッシュを生成して3Dソフトウェアで利用するツールです。READMEの例では、生成メッシュをBlenderに取り込み水のアニメーションに利用できると説明しています。

## 依存関係

- README本文では、ビルドや実行に必要な依存関係の一覧は確認できません。

## 実行条件

- READMEはCLI、Rustライブラリ、Pythonバインディングの提供を記載しています。入力形式は.vtk/.vtu、.bgeo、.ply、.json、粒子位置配列を含むバイナリ.xyz。再構成には元のSPHシミュレーションで使ったkernel radiusとparticle radius、およびmarching cubes解像度が必要です。OS別の実行条件はREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI導入例は `cargo install splashsurf` です。再構成では粒子データを入力し、元シミュレーションのkernel radius・particle radiusとmarching cubes解像度を指定します。Blender連携には公式Blender拡張リポジトリのsplashsurf_studioが案内されています。具体的なコマンド例やアドオンの導入手順はこのREADME抜粋では確認できません。

## 変更履歴

- 2026-12-24: 初回登録
