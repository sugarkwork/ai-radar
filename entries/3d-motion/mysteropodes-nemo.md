---
name: "Nemo"
genre: "3d-motion"
url: "https://github.com/mysteropodes/nemo"
flags: ["unverified"]
risk_notes: "早期アルファ版。作者は不具合やファイル形式の破壊的変更を警告している。デスクトップのパッケージ版は未公開。Kitsu連携は実際の制作環境で未検証とされる。"
repo: "mysteropodes/nemo"
stars: 30
forks: 4
open_issues: 128
size_kb: 186073
language: "JavaScript"
created: "2026-07-13"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:14:09.182633+00:00"
---

# Nemo

## 出来ること

- READMEによると、同一ドキュメントでベクター描画とキーフレームアニメーションを編集できる。2枚のキーフレーム間の自動中割り、イージング曲線、モーションパス、メッシュ変形、親子付け、ボーンとIK、3Dレイヤー、GPUエフェクトを備える。MP4、MOV、WebM、GIF、PNG連番などに書き出せる。

## 目的・背景

- 作者は、無料で使えるモーション設計とフレーム単位の描画を一つのアプリにまとめることを目的としている。編集、合成、サウンド設計などは今後の構想として記載されている。

## 依存関係

- READMEではPaper.jsがドキュメントモデルを保持し、velloベースのRust/WebGPUレンダラーが描画を担当する。デスクトップ版はTauri v2。UIやツールはJavaScriptで実装されている。Rust/Wasm部分の変更時にはwasm-packで再ビルドする。

## 実行条件

- ブラウザー版にはWebGPU対応ブラウザーが必要。READMEは最近のChrome、Edge、Safari 26以降を挙げる。デスクトップ版はソースからビルドする。

対応言語: アプリ内チュートリアルは英語、フランス語、日本語、スペイン語。編集機能の入力・出力言語については記載なし。（出典: https://github.com/mysteropodes/nemo）
日本語対応: アプリ内チュートリアルに日本語あり。その他の機能の日本語対応は不明。（出典: https://github.com/mysteropodes/nemo）

## 最短手順

- ブラウザー版は https://nemomotion.org を開く。ソースから試す場合は npm install を実行し、デスクトップ版は npm run dev、ブラウザー版は npm run serve を実行する。geometry-wasm の変更時は同ディレクトリで wasm-pack build --target web --out-dir ../src/wasm を実行する。

## 変更履歴

- 2026-12-25: 初回登録
