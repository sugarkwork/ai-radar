---
name: "Sprite Baker"
genre: "3d-motion"
url: "https://github.com/elvisbrevi/sprite-baker"
repo: "elvisbrevi/sprite-baker"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEでライセンスの記載を確認できないため、利用・再配布条件は不明。READMEの動作確認環境はUbuntu 24.04、Rust 1.100、Blender 5.3.1。ほかのOSでの実行条件はREADMEに記載がない。 GitHub APIでライセンスを確認できていません。"
stars: 2
forks: 0
open_issues: 0
size_kb: 6007
language: "Rust"
created: "2026-12-27"
updated: "2026-12-31"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2137866231726080289"]
fetched_at: "2026-12-31T21:19:34.611657+00:00"
---

# Sprite Baker

## 出来ること

- 3Dアニメーションのクリップから、指定したカメラ角度とフレーム数で2Dスプライトシートを作成する。フレーム抽出は均等間隔または動きの変化に応じたキーポーズ方式を選べる。透過PNG、JPEG、WebP、GIF、フレーム別PNGなどを出力でき、JSON manifestには各フレームの位置や時間などが記録される。

## 目的・背景

- アニメーションクリップを2Dスプライト素材に変換し、フレームのタイミングやモデル原点の位置をmanifestで参照できるようにする。READMEは、複数クリップ間でスケールと原点を揃える場合に`--fit`を使う方法も説明している。

## 依存関係

- GUIの実行にはRustとCargoが必要。モデルの読み込みやキャプチャ設定の変更にはBlenderが必要で、READMEはBlenderに同梱されるPythonインタープリターとNumPyを使うと説明している。Linuxではネイティブビルド依存パッケージの導入例が掲載されている。

## 実行条件

- リポジトリのルートで`cargo run --locked`を実行するとデスクトップエディターを起動できる。CLIは`cargo install --path . --locked --no-default-features`で導入でき、ディスプレイサーバーなしで動作するとREADMEに記載されている。Linux向けパッケージの実行例もある。READMEでテスト済みとされる環境はUbuntu 24.04、Rust 1.100、Blender 5.3.1。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. RustとCargoを用意し、モデルの読み込みや設定変更を行う場合はBlenderも導入して`blender --version`が通ることを確認する。
2. リポジトリのルートで`cargo run --locked`を実行する。
3. モデルを開いてアニメーションクリップを選び、カメラ角度、フレーム数、キーポーズまたは均等抽出、セルサイズや列数を設定する。
4. 出力先と形式を選んでExportする。

CLIでは、例として`sprite-baker bake examples/courier.glb --clip Run --frames 8 --columns 4 --size 320 --yaw 32 --elevation 9 --format png,gif --out output/run`を実行する。READMEではPNG、GIF、JSON manifestが出力される例を示している。

## 変更履歴

- 2026-12-31: 初回登録
