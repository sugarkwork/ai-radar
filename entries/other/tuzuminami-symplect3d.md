---
name: "symplect3d"
genre: "other"
url: "https://github.com/tuzuminami/symplect3d"
repo: "tuzuminami/symplect3d"
license: "MIT"
language: "Rust"
created: "2026-12-27"
updated: "2026-12-28"
forks: 0
open_issues: 16
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 606
archived: false
flags: ["unverified"]
risk_notes: "READMEの検証環境・数値・結果は作者による報告で、独立実測ではない。投稿文にあるCodex AstraとClaude Opus 5.6の利用については、提示されたREADME範囲で確認できない。"
stars: 12
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tuzuminami/status/2137192302661480680"]
fetched_at: "2026-12-28T00:03:37.205137+00:00"
---

# symplect3d

## 出来ること

- READMEによると、Rust製のライブラリとCLIでプロシージャルな3Dシーンを生成し、BeautyとClayのレンダリング、自然環境音の合成を行う。SDF、フィールド、粒子カーネルを組み合わせる設計で、CPUバックエンドはRayonを利用する。READMEには、両パスで共有するレイのヒット結果により形状が一致すること、Clayを単一輝度値から符号化してRGB各値を一致させることが記載されている。これらはREADMEに示された仕様と作者の報告であり、独立検証ではない。

## 目的・背景

- READMEはNVIDIA Warpの設計から着想を得たと説明し、CUDAに依存しないRust実装として、外部メッシュ、写真テクスチャ、映像、音声サンプルを使わないプロシージャル制作を掲げている。READMEには将来のwgpuバックエンドを想定した設計との説明があるが、現行の対応範囲としては扱わない。

## 依存関係

- ビルドにはRustとCargo 1.85以上（Edition 2021）が必要。診断スクリプトには任意でPython 3.10以上、OpenCV、NumPyを使用し、動画関連にはFFmpeg（libx265）とFFprobeが任意で必要とREADMEに記載されている。

## 実行条件

- README記載の作者検証環境はDebian GNU/Linux 13、x86_64、Rust/Cargo 1.85.1。macOS Apple Siliconでの検証報告もある。Linux ARM64、Intel Mac、Windowsは未検証とREADMEに明記。作者報告では、両OSでテストやレンダー確認を実施している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`cargo build --release`でビルド後、`symplect3d info`と`list-scenes`で情報・シーン一覧を確認する。レンダー例は`render --scene sunset_pole_clouds --pass both`に幅・高さ・フレーム等を指定し、`--out`と`--qa-json`で出力する。BeautyとClayの画像を確認する場合、Python環境に`opencv-python-headless`と`numpy`を用意し、`scripts/qa_diagnostics.py`へ両画像とQA JSONを渡す。

## 変更履歴

- 2026-12-28: 初回登録
