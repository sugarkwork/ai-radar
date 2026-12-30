---
name: "reader3"
genre: "other"
url: "https://github.com/karpathy/reader3"
repo: "karpathy/reader3"
license: "unknown"
stars: 3947
language: "Python"
created: "2025-11-18"
updated: "2025-11-18"
forks: 495
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 271
archived: false
flags: ["unverified"]
risk_notes: "作者は本プロジェクトをサポートせず、現状のまま提供すると明記。READMEには依存関係の詳細・対応OS・実行条件の説明がない。元投稿の説明と対象リポジトリの内容は一致しない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2138123665031971287"]
fetched_at: "2026-12-30T06:01:17.911796+00:00"
---

# reader3

## 出来ること

- EPUB書籍を章ごとに読み進められる、軽量なセルフホスト型リーダー。章の本文をコピーしてLLMに渡し、読書しながら内容についてやりとりする用途をREADMEが説明している。

## 目的・背景

- 作者は、EPUBの章をLLMにコピーして本を一緒に読む使い方を示すために作ったと説明している。READMEでは、プロジェクトは現状のまま提供され、作者によるサポートや今後の改善予定はないとしている。

## 依存関係

- READMEはuvを使用すると記載している。その他の依存関係はREADMEに記載なし。

## 実行条件

- README記載の例では、EPUB3ファイルをプロジェクトディレクトリに置き、`uv run reader3.py dracula.epub`で書籍データを作成する。その後、`uv run server.py`でサーバーを起動し、`localhost:8123`を開く。OSや追加の実行条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. EPUBファイルをプロジェクトディレクトリに置く。
2. `uv run reader3.py dracula.epub`を実行する。READMEの例では`dracula_data`ディレクトリが作成される。
3. `uv run server.py`を実行する。
4. ブラウザーで`localhost:8123`を開く。

## 変更履歴

- 2026-12-30: 初回登録
