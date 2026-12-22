---
name: "Aertak Reality Studio"
genre: "3d-motion"
url: "https://github.com/MiroRavaProj/Aertak-Reality-Studio"
flags: ["unverified"]
risk_notes: "READMEの速度例は作者の報告。性能と対応GPUの実動作は独立確認していない。"
repo: "MiroRavaProj/Aertak-Reality-Studio"
stars: 69
forks: 6
open_issues: 19
size_kb: 109255
language: "Python"
created: "2026-12-13"
updated: "2026-12-20"
archived: false
license: "BSD-3-Clause"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134837821055877593"]
fetched_at: "2026-12-21T10:44:53.938266+00:00"
---

# Aertak Reality Studio

## 出来ること

- 写真フォルダーや動画からカメラ位置を推定し、3D Gaussian Splatモデル、GeoTIFF形式のオルソ画像・表面モデルを生成する。距離・面積・体積の測定、CSV・GeoJSON出力、カメラ経路に沿ったMP4記録もREADMEに記載されている。

## 目的・背景

- 撮影画像からデジタルツインを構築する。GPSなしでもモデルを生成できるが、地理参照は付かないと作者は説明している。

## 依存関係

- READMEではVulkanまたはDirect3D 12対応GPUを要求する。CUDAは不要とされる。大規模プロジェクトには12 GB以上のVRAMを推奨している。

## 実行条件

- Windows 10/11 64-bit。Direct3D 12ではShader Model 6.6が条件。Apple Silicon向けにはmacOS 26以降のアプリがあると記載されている。Windowsインストーラーは未署名で、管理者権限を要求する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- [最新リリース](https://github.com/MiroRavaProj/Aertak-Reality-Studio/releases/latest)からWindows用Setupを取得して実行する。プロジェクト保存先を選び、New projectで写真フォルダーまたは動画を追加する。プリセットを選びStartを押す。

## 変更履歴

- 2026-12-22: 初回登録
