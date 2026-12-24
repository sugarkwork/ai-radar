---
name: "AnyMachine"
genre: "3d-motion"
url: "https://github.com/apekshik/anymachine"
repo: "apekshik/anymachine"
license: "MIT"
stars: 1700
language: "Python"
created: "2026-11-04"
updated: "2026-12-09"
forks: 178
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 28
size_kb: 287144
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行結果・検証値は作者側の報告で、独立した再現確認はしていない。リポジトリ内の実験には、形状が参照画像より簡素な例や、制御の組み合わせで検証に失敗する例も含まれる。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ShipOnGamejam/status/2123341639896945087"]
fetched_at: "2026-12-24T22:46:20.131561+00:00"
---

# AnyMachine

## 出来ること

- Blender Pythonスクリプトで、参照画像から機械の形状・部品・リグ・アニメーションを組み立てる例や、参照シートを使って複雑な静的オブジェクトを部品ごとに作る方法を掲載。生成メッシュを皮膚として扱い、可動部を作り直してパラメーター化・検査する実験も含む。ハードサーフェス向けの関数ライブラリ `hardsurface/hs_ops.py` には、面の分割、へこみ、指定箇所のベベル、ブーリアン、メッシュ検査の機能がある。

## 目的・背景

- 機械の可動部を制御できる形状・リグとして作り、パラメーターを動かした際の干渉などを検査する方法を示す。READMEでは、参照から作る機械、参照シートから作る静的物体、生成メッシュを基にリグを作る方式を分けて紹介している。生成メッシュ方式は「experiments」と明記され、エンドポイントはまだない。

## 依存関係

- README記載のStiltビルドはBlender 5.2を使用し、ビルドスクリプト自体には他の依存物は不要とされる。参照画像の生成用スクリプト `stilt/edit.ps1` と `stilt/video.ps1` は `FAL_KEY` が必要。

## 実行条件

- Stiltのビルド、レンダー、GLB検証にはBlenderをバックグラウンド実行するコマンドが示されている。テクスチャベイクを省略する場合は `-- --no-bake` を指定できる。ハードサーフェスライブラリはヘッドレスBlender Pythonで、アドオン不要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Stiltを再構築するには、リポジトリのルートで `blender --background --python stilt/build_stilt.py` を実行する。レンダーは `blender --background stilt/stilt.blend --python stilt/render_stilt.py -- 3q cu check`、GLB検証は `blender --background --python stilt/verify_glb.py`。READMEではビルドにテクスチャベイクを含め約80秒としている。

## 変更履歴

- 2026-12-24: 初回登録
