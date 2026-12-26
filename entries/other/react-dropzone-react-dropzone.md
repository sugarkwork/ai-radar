---
name: "react-dropzone"
genre: "other"
url: "https://github.com/react-dropzone/react-dropzone"
repo: "react-dropzone/react-dropzone"
license: "MIT"
stars: 11119
language: "TypeScript"
created: "2014-09-27"
updated: "2026-12-23"
forks: 810
open_issues: 11
commits_30d: 26
commit_cadence: "daily"
commits_90d: 84
size_kb: 6809
archived: false
flags: ["unverified"]
risk_notes: "自然言語の対応範囲と日本語対応はREADMEで確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2135953856253284813"]
fetched_at: "2026-12-26T00:18:02.803915+00:00"
---

# react-dropzone

## 出来ること

- ReactでHTML5準拠のファイル用ドラッグ＆ドロップ領域を作成できる。hookまたはラッパーコンポーネントを使い、受け入れたファイルをコールバックで受け取れる。

## 目的・背景

- ファイルのドラッグ＆ドロップ領域をReactアプリに組み込むためのライブラリ。ファイル内容の読み取りにはFileReader APIを使う例がREADMEにある。

## 依存関係

- READMEにはReactを使った利用例が記載されている。個別のReactバージョン要件は提示されたREADME抜粋では確認できない。

## 実行条件

- npmまたはYarnで導入する。READMEによるとESM、CommonJS、TypeScript型を同梱し、Vite、webpack、Rspackなどの現代的なバンドラーで利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install react-dropzone` を実行し、`useDropzone`から`getRootProps`と`getInputProps`を取得する。前者をドロップ領域の要素、後者を`<input>`に適用し、`onDrop`で受け入れたファイルを処理する。

## 変更履歴

- 2026-12-26: 初回登録
