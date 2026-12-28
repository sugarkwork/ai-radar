---
name: "ruviz"
genre: "other"
url: "https://github.com/Ameyanagi/ruviz"
repo: "Ameyanagi/ruviz"
license: "unknown"
stars: 77
language: "Rust"
created: "2025-09-07"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 61
size_kb: 186224
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137533214868774986"]
fetched_at: "2026-12-28T15:13:57.517310+00:00"
---

# ruviz

## 出来ること

- Rustで2D・3Dの科学・技術図表を作成できる。READMEでは、30種類のプロット形式（`3d` feature有効時は34種類）、PNG・SVG・PDFへの出力、Typst数式、国際文字の描画、アニメーション、PythonおよびWebAssemblyバインディングを紹介している。PDF出力には`pdf` feature、数式には`typst-math` feature、3D描画には`3d` featureが必要。

## 目的・背景

- READMEは、figureやaxesを別々に扱わず、`Plot::new()`から系列追加、設定、保存へつなぐビルダー形式を説明している。投稿では、Pythonとの行き来を減らしてRust内で作図する用途を紹介している。

## 依存関係

- READMEに依存クレートの一覧や全依存関係の説明は見当たらない。機能によって`3d`、`pdf`、`typst-math`などのfeatureを有効にする。

## 実行条件

- READMEの導入例はCargo.tomlの依存指定を`ruviz = "0.17.0"`としている。WebAssemblyではファイルパスを使う保存処理ではなく、`render_png_bytes`または`render_to_svg`などのメモリ内出力を使うよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargo.tomlに`ruviz = "0.17.0"`を追加し、`use ruviz::prelude::*;`を読み込む。`Plot::new().line(&x, &y).title("Quadratic Function").xlabel("x").ylabel("y = x^2").save("quadratic.png")?;`の形で系列・設定をつなぎ、PNGに保存する。

## 変更履歴

- 2026-12-28: 初回登録
