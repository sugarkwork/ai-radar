---
name: "SynapsCAD"
genre: "3d-motion"
url: "https://github.com/timschmidt/synaps-cad"
repo: "timschmidt/synaps-cad"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはOpenSCAD互換性が不完全なearly prototypeと説明している。実用性・再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
stars: 395
forks: 24
open_issues: 0
size_kb: 5783
language: "Rust"
created: "2026-02-27"
updated: "2026-12-31"
archived: false
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2138909107948265846"]
fetched_at: "2027-01-02T05:07:53.547083+00:00"
---

# SynapsCAD

## 出来ること

- OpenSCAD実行ファイルを呼び出さずにOpenSCADソースを解析・評価し、Bevyのビューポートで結果を表示する。STL、OBJ、3MFを書き出せる。ローカルまたはホスト型の言語モデルに現在のデザインの修正を依頼できる。コンパイラはRustライブラリとしても利用可能。

## 目的・背景

- OpenSCAD編集、CSG評価、インタラクティブな可視化、AI支援モデリングをRustアプリにまとめる。数値はHyperrealのRealとして扱い、整数比や記号的なπを保つ設計と説明されている。

## 依存関係

- README記載の主要構成は、OpenSCAD構文解析のopenscad-rs、CSG・ジオメトリ層のcsgrsとHyper系ライブラリ、アプリケーション層のBevy 0.15およびbevy_egui。AIにはgenaiまたはブラウザーHTTPを利用する。

## 実行条件

- 安定版Rustツールチェーンをインストールし、Cargo.tomlで指定されたHyper依存リポジトリの隣に本リポジトリを配置して `cargo run --locked` を実行する。Linux、macOS、Windows向けのビルド済み成果物もReleasesで配布とREADMEに記載。Web版はブラウザー内で動作し、ネイティブ永続化、クリップボード画像取得、モデル書き出しを省く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 安定版Rustを用意し、README記載どおり依存リポジトリと配置して `cargo run --locked` を実行する。エディターでOpenSCADソースを編集してCompileを選ぶ。ビューポートは中または右ボタンのドラッグで回転、Shift+中ボタンのドラッグでパン、ホイールでズームできる。

## 変更履歴

- 2027-01-02: 初回登録
