---
name: "tinyasr"
genre: "other"
url: "https://github.com/dkaraush/tinyasr"
repo: "dkaraush/tinyasr"
license: "GPL-3.0"
stars: 775
language: "HTML"
created: "2026-11-09"
updated: "2026-12-23"
forks: 85
open_issues: 14
commits_30d: 53
commit_cadence: "daily"
commits_90d: 91
size_kb: 2023221
archived: false
flags: ["unverified"]
risk_notes: "速度・精度の数値および対応言語数はREADMEの記載に基づく作者提示で、独立検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/greatYiTin/status/2137169449707094122"]
fetched_at: "2026-12-27T13:07:14.885449+00:00"
---

# tinyasr

## 出来ること

- READMEによると、INT4量子化モデルを利用する軽量な音声認識ライブラリです。ブラウザではWebAssemblyで利用でき、ストリーミング認識と録音完了後のチャンク単位の全体文脈処理、句読点・大文字化・単語タイムスタンプ・段落分割・VAD・発話終了検出を備えると説明されています。README掲載の速度・精度値は作者提示であり、独立実測ではありません。

## 目的・背景

- READMEは、約30〜38 MiBのモデルで75言語を対象に、モバイル・デスクトップ・ブラウザでオンデバイス音声認識を行うことを掲げています。

## 依存関係

- READMEは「zero dependencies」と説明し、ARM、x86_64、WebAssembly向けのSIMDカーネルを挙げています。

## 実行条件

- READMEにはブラウザ（WebAssembly）とネイティブ環境の記載があります。ネイティブのC APIライブラリをビルドする手順はRustのCargoを使用します。

対応言語: READMEは75言語とスクリプト変種を対象とすると記載。抜粋内で確認できる例に日本語（漢字＋かな、ひらがな、カタカナ）がある。（出典: https://github.com/dkaraush/tinyasr）
日本語対応: READMEのベンチマーク表に日本語（漢字＋かな、ひらがな、カタカナ）の評価行があり、ASR入力の対象として記載されています。（出典: https://github.com/dkaraush/tinyasr）

## 最短手順

- ネイティブのC APIライブラリは、README記載のコマンド `cargo build --release --features c-api` でビルドします。成果物は `target/release/libtinyasr.a`、ヘッダーは `include/tinyasr.h` と `include/tinylid.h` です。ブラウザ向けにはREADMEにLive Web Demoへのリンクがあります。

## 変更履歴

- 2026-12-27: 初回登録
