---
name: "Rough Notation"
genre: "other"
url: "https://github.com/rough-stuff/rough-notation"
repo: "rough-stuff/rough-notation"
stars: 9795
forks: 241
open_issues: 34
size_kb: 69
language: "TypeScript"
created: "2020-05-25"
updated: "2024-03-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:43:45.157610+00:00"
---

# Rough Notation

## 出来ること

- Web要素に下線、囲み、ハイライトなどの手描き風注釈を表示する。注釈の色、線幅、描画時間を設定でき、グループ化して順番に描画できる。

## 目的・背景

- RoughJSを使い、Webページ上の要素に手描き風の注釈を加えるJavaScriptライブラリ。

## 依存関係

- READMEでは描画にRoughJSを使用すると説明。依存パッケージの完全な一覧は添付資料に記載なし。

## 実行条件

- npmまたはunpkg経由で導入できる。注釈対象のDOM要素が必要。対象要素の兄弟としてSVGを追加するため、table内では内容をspanやdivで包む方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install --save rough-notation` を実行する。
2. `import { annotate } from 'rough-notation';` で読み込む。
3. `const a = annotate(document.querySelector('#myElement'), { type: 'underline' });` で注釈を作成する。
4. `a.show();` で表示する。

## 変更履歴

- 2026-12-22: 初回登録
