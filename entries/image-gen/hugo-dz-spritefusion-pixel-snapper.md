---
name: "Sprite Fusion Pixel Snapper"
genre: "image-gen"
url: "https://github.com/Hugo-Dz/spritefusion-pixel-snapper"
repo: "Hugo-Dz/spritefusion-pixel-snapper"
stars: 3731
forks: 237
open_issues: 1
size_kb: 1117
language: "Rust"
created: "2025-11-24"
updated: "2026-10-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2135412549810336158"]
fetched_at: "2026-12-23T07:37:01.200223+00:00"
---

# Sprite Fusion Pixel Snapper

## 出来ること

- READMEによると、画像の画素を一定のグリッドに揃え、色数やHEXパレットを指定できる。PNG/JPEGの入力とディレクトリ単位の処理に対応する。

## 目的・背景

- AI生成のピクセルアートなどで生じる画素の位置・サイズのばらつきや色の不統一を整える用途。効果は作者の説明に基づく。

## 依存関係

- CargoでのインストールとソースビルドにはRustが必要。WASMビルドにはwasm-packを使用する。

## 実行条件

- CLIはインストール後に単体のネイティブバイナリとして動作する。色数の既定値は16。--pixel-sizeは1以上、画像の短辺の半分以下。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cargo install spritefusion-pixel-snapper` で導入する。
2. `spritefusion-pixel-snapper input.png output.png 16` を実行する。
3. 必要に応じて `--pixel-size 8` または `--palette "0d2b45,203c56,544e68,8d697a"` を指定する。

## 変更履歴

- 2026-12-23: 初回登録
