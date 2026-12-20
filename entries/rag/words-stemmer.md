---
name: "stemmer"
genre: "rag"
url: "https://github.com/words/stemmer"
repo: "words/stemmer"
stars: 137
forks: 8
open_issues: 0
size_kb: 209
language: "JavaScript"
created: "2014-06-13"
updated: "2022-11-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:59:59.519146+00:00"
---

# stemmer

## 出来ること

- Porter stemming algorithmで文字列から語幹を抽出する。例では considerations を consider に変換する。検索システム全体の実装はREADMEに示されていない。

## 目的・背景

- 語形の異なる単語を語幹に変換して比較するためのJavaScriptパッケージ。READMEでは典型的な入力を英単語としている。

## 依存関係

- ESM専用。Denoやブラウザーではesm.sh経由の読み込み例がある。パッケージ内部の依存関係はREADMEに記載されていない。

## 実行条件

- README記載のNode.jsは14.14+、16.0+。Denoと現行ブラウザーにも対応すると作者は説明している。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install stemmer` を実行し、`import {stemmer} from 'stemmer'` で読み込む。`stemmer('considerations')` の戻り値はREADMEの例では `consider`。CLIでは `stemmer considerations` を使用する。

## 変更履歴

- 2026-12-20: 初回登録
