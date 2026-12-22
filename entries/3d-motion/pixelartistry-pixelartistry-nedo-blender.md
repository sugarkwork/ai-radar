---
name: "NeDO Cloth Bridge for Blender (PixelArtistry)"
genre: "3d-motion"
url: "https://github.com/pixelartistry/PixelArtistry-NeDO-Blender"
flags: ["unverified"]
risk_notes: "作者によるWindows環境での報告。Linuxでの動作は作者も未確認。配布済みNeDO学習済み重みは非商用・研究用途限定。独自学習でもデータの商用利用条件を満たす必要がある。"
repo: "pixelartistry/PixelArtistry-NeDO-Blender"
stars: 12
forks: 1
open_issues: 0
size_kb: 422
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "GPL-3.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134553638953742787"]
fetched_at: "2026-12-21T07:04:33.422324+00:00"
---

# NeDO Cloth Bridge for Blender (PixelArtistry)

## 出来ること

- アニメーション付き人体メッシュと衣服を指定し、NeDOで衣服をシミュレーションする。結果は新しいオブジェクトとして追加され、元の衣服は非表示になる。人体の頂点数が一定であることが必要。

## 目的・背景

- NeDOのニューラル衣服ソルバーをBlenderから操作する非公式アドオン。NeDO本体の公式プロジェクトではない。

## 依存関係

- Git、uv、NVIDIA GPUと対応ドライバーが必要。インストーラーがNeDO環境を準備する。既定の重みはNeDOコードに付属するとREADMEは説明している。

## 実行条件

- Windows 10/11 64bit、Blender 4.2以上。Linux環境の探索機能はあるが未確認。衣服は単層の開いたメッシュとし、開始時に人体との間隔を0.5〜1.5cm程度設ける。結果の再生用に.blendファイルの隣にnedo_cacheを保持する。配布済み重みは非商用・研究用途限定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Gitとuvを用意し、Install_NeDO.batを実行する。
2. BlenderのPreferences → Add-ons → Install from Diskでnedo_bridge.pyを選び、有効化する。
3. demo/nedo_demo.blendを開き、N → NeDO → Simulate with NeDOを押す。
4. Done表示後にSpaceで再生する。

## 変更履歴

- 2026-12-22: 初回登録
