---
name: "react-xarrows"
genre: "coding-agent"
url: "https://github.com/Eliav2/react-xarrows"
repo: "Eliav2/react-xarrows"
license: "MIT"
stars: 615
language: "TypeScript"
created: "2020-04-04"
updated: "2026-12-01"
forks: 79
open_issues: 27
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 6991
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136369130190385319"]
fetched_at: "2026-12-25T23:37:12.528859+00:00"
---

# react-xarrows

## 出来ること

- Reactコンポーネント間に矢印や線を描画する。接続元・接続先はID文字列またはReact refで指定できる。色、線幅、アンカー位置、線の経路、ラベルなどのpropsを設定できる。

## 目的・背景

- Reactの画面上でコンポーネント同士を線で結び、関係を表示するためのライブラリ。READMEは、単純なAPIとカスタマイズ性、およびキャッシュされたprops解析による効率性を特徴として挙げている（効率性はREADME上の説明で、独立した測定結果は示されていない）。

## 依存関係

- READMEによると実行時依存関係はなく、Reactのみpeer dependency。V2のドラッグ例ではreact-draggableも使用する。

## 実行条件

- READMEはnpmまたはYarnでの導入を案内し、ESM、CommonJS、UMD形式を提供すると記載。具体的なReact対応バージョンやOS要件は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install react-xarrows`で導入する。Reactコンポーネント内で`Xarrow`を読み込み、`start`と`end`に要素のIDまたはrefを渡す。V2で要素の移動などに合わせて矢印を更新する場合は、矢印と接続要素を`Xwrapper`で囲み、接続要素側で`useXarrow()`から得た更新関数をイベントに渡す。

## 変更履歴

- 2026-12-25: 初回登録
