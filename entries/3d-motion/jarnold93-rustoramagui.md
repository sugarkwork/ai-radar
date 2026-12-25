---
name: "Rust'o'rama"
genre: "3d-motion"
url: "https://github.com/Jarnold93/RustORamaGUI"
repo: "Jarnold93/RustORamaGUI"
stars: 9
forks: 0
open_issues: 0
size_kb: 5156
language: "Rust"
created: "2026-12-10"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133343918674546937"]
fetched_at: "2026-12-25T08:55:44.479838+00:00"
---

# Rust'o'rama

## 出来ること

- 作者のREADMEによると、ブラケット露出のHDR合成、16Kの32-bit EXR／Radiance HDR出力、最大30K×15Kの16-bit TIFFバックプレート出力に対応する。塗りつぶし・クローン・クロップの編集をプロジェクトに保存し、書き出し時に再適用できる。VFXモードにはBlender用DomeLightリグのPython出力とUSD出力がある。フォーカススタッキングも利用できる。

## 目的・背景

- VFX用HDRIや高解像度360°バックプレートの制作を目的としたRust製デスクトップツール。DoG/RootSIFT、球面RANSAC、バンドル調整で位置合わせを行い、wgpuでタイル単位のワープと合成を処理すると作者は説明している。

## 依存関係

- GUIはeframe/egui、GPU処理はwgpuを使用。RAW/DNGにはrawler、HEIC/HEIFにはOS側のデコード機構などを使用する。READMEではLinuxのHEIC/HEIFデコードにheif-convertまたはffmpegを挙げている。

## 実行条件

- Rust 2024 Editionのツールチェーン（rustc 1.85以上）と、Vulkan・DirectX 12・Metalのいずれかに対応するGPUが必要。Windows、macOS、LinuxについてREADMEにはHEIC/HEIFの処理方法が記載されている。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、ルートで `cargo run --release -p stitch-gui` を実行する。CLIでは `cargo run --release -p stitch-cli -- stitch path/to/frames/*.dng --projection equirectangular --width 16384 --height 8192 --crop --exposure-comp --optimize-distortion --out-exr panorama_16k.exr --out-png preview.png` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
