---
name: "canvas"
genre: "other"
url: "https://github.com/tdewolff/canvas"
repo: "tdewolff/canvas"
license: "MIT"
stars: 1854
language: "Go"
created: "2017-05-20"
updated: "2026-12-30"
forks: 133
open_issues: 34
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 125763
archived: false
flags: ["unverified"]
risk_notes: "READMEは本番環境での利用可否を利用者の判断に委ね、実装の複雑さやテストカバレッジ不足に伴うバグの可能性を述べている。README記載の機能について独立した動作確認はしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130218328052453801"]
fetched_at: "2027-01-02T01:39:57.922373+00:00"
---

# canvas

## 出来ること

- Goからベクター描画を行い、SVG、PDF、EPS、ラスター画像、HTML Canvas、OpenGL、Gio、Fyneへ出力または描画できる。パスの平坦化・ストローク・破線・ブーリアン演算、LaTeX数式のパス化、高度なテキスト組版に対応するとREADMEに記載されている。

## 目的・背景

- Go向けの共通ベクター描画先として説明されており、READMEはCairoまたはnode-canvasのGo版代替と位置づけている。

## 依存関係

- テキスト整形ではHarfBuzzによる文字シェーピングとFriBidiによる双方向テキスト処理を利用でき、どちらもネイティブGo実装とCGO実装があるとREADMEに記載されている。全機能の依存関係はREADMEの提示部分だけでは特定できない。

## 実行条件

- Goライブラリ。HTML CanvasはWASM経由で利用できるとREADMEに記載されている。必要なGo版や各レンダラーの追加実行条件は提示されたREADME本文から確認できない。

対応言語: テキスト描画はラテン、キリル、デーヴァナーガリー、アラビア、ヘブライ、漢字などの文字体系と、左横書き・右横書き・縦書き方向に対応するとREADMEに記載されている。対応範囲は利用する文字シェーピング等の構成に依存する可能性がある。（出典: https://github.com/tdewolff/canvas）
日本語対応: 漢字を含む文字体系への対応が明記されている。日本語テキストの具体的な対応範囲や条件はREADMEの記述だけでは確定できない。（出典: https://github.com/tdewolff/canvas）

## 最短手順

- READMEはAPIドキュメントとユーザーガイドを案内しているが、提示された本文には導入・実行の具体的なコマンドや最小コード例がない。

## 変更履歴

- 2027-01-02: 初回登録
