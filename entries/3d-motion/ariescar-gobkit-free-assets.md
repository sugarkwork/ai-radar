---
name: "Gobkit Free 3D Assets"
genre: "3d-motion"
url: "https://github.com/Ariescar/gobkit-free-assets"
repo: "Ariescar/gobkit-free-assets"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはCC0 1.0と記載していますが、LICENSE本文は今回の確認資料に含まれていないため、ライセンス条文との照合は未確認です。 GitHub APIでライセンスを確認できていません。"
stars: 6
forks: 2
open_issues: 0
size_kb: 948
language: "HTML"
created: "2026-07-25"
updated: "2026-10-24"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135782486739157050"]
fetched_at: "2026-12-23T18:49:18.032890+00:00"
---

# Gobkit Free 3D Assets

## 出来ること

- READMEによると、低ポリゴンのGLBモデルを収録。ミニオン8体と動物10体はリグ付き、環境プロップ41点と組み立て済みシーンは静的モデル。各モデルはテクスチャを含む単体GLBと説明されている。Three.js、Unity、Unreal、Godotでの利用をREADMEが案内している。

## 目的・背景

- ゲームなどで使える低ポリゴン3Dアセットを提供するリポジトリ。リポジトリ内のGLBは単一のベイク済みトラックにフレーム範囲で動作が格納され、ライブマニフェスト経由のパックは名前付きの個別クリップを使うとREADMEに記載されている。

## 依存関係

- Three.jsの例では`three/addons/loaders/GLTFLoader.js`のGLTFLoaderと`THREE.AnimationMixer`を使用する。READMEはUnity、Unreal、Godotにも言及するが、各エンジンの具体的な依存関係は今回確認した資料には記載がない。

## 実行条件

- READMEのThree.js例では`animal/Corgi.glb`を読み込み、アニメーションのフレーム範囲をidle 0–29、attack 30–59、dead 60–89、walk 90–119（24 fps）としている。idle・attack・walkはループ、deadは一度再生して保持する案内がある。モデルのバインドポーズは+Z向きで、モデルごとのスケールは均一ではないとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Three.jsでGLTFLoaderを使って`animal/Corgi.glb`を読み込み、`gltf.scene`をシーンに追加する。`THREE.AnimationMixer(gltf.scene)`を作成し、READMEの例では`gltf.animations[0]`を取得して`clipAction(clip).play()`で再生する。リポジトリ内のGLBは単一トラックのため、README記載のフレーム範囲を参照する。

## 変更履歴

- 2026-12-23: 初回登録
