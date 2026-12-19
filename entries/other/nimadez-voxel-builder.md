---
name: "Voxel Builder"
genre: "other"
url: "https://github.com/nimadez/voxel-builder"
repo: "nimadez/voxel-builder"
license: "GPL-3.0"
stars: 1
language: "JavaScript"
created: "2026-11-29"
updated: "2026-11-29"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 27212
archived: false
flags: ["unverified"]
risk_notes: "機能、実行条件、制約は添付された公式READMEの記載に基づく。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/dextune/status/2121981299564982406"]
fetched_at: "2026-12-19T10:08:27.020272+00:00"
---

# Voxel Builder

## 出来ること

- 公式READMEでは、terrain/cube/sphereなどの生成、対称描画・塗装、モデル・画像・テキストのボクセル化、GPU path tracerによるレンダリングを機能として挙げている。ボクセルを編集可能なメッシュにベイクし、書き出したGLBをボクセルへ戻す機能も記載。JSONおよびMagicaVoxel VOXで保存・読み込み、GLB/GLTF/OBJ/STL/PLYへ書き出せる。

## 目的・背景

- ボクセルを作成・編集・レンダリングし、メッシュとの相互変換や複数形式への入出力を行う3Dモデリングアプリ。READMEはブラウザーで動作するアプリと説明している。

## 依存関係

- READMEのCreditsにはBabylon.js、Three.js、Three-mesh-bvh、Three-gpu-pathtracer、Electronなどが記載されている。

## 実行条件

- README記載の対応環境はElectron（推奨）、デスクトップ/モバイル版Firefox、デスクトップ/モバイル版Chrome。Electronでの起動は、リポジトリを取得してElectronをelectronディレクトリに展開し、プロジェクト内でelectron .を実行する。Node.jsではプロジェクト内でnode server.jsを実行する。大きなボクセル数ではElectronを推奨し、高負荷時の低FPS、ブラウザー保存容量の制限など既知の問題がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) git clone https://github.com/nimadez/voxel-builder 2) cd voxel-builder 3) Electronを使う場合はElectronの配布物を取得してelectron/へ展開し、electron . を実行。Node.jsを使う場合は node server.js を実行。更新は python3 update.py と記載されている。

## 変更履歴

- 2026-12-19: 初回登録
