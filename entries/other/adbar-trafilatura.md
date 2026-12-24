---
name: "Trafilatura"
genre: "other"
url: "https://github.com/adbar/trafilatura"
repo: "adbar/trafilatura"
license: "Apache-2.0"
stars: 7374
language: "Python"
created: "2019-04-08"
updated: "2026-12-22"
forks: 556
open_issues: 55
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 62136
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:20:26.118731+00:00"
---

# Trafilatura

## 出来ること

- Webから本文、メタデータ、コメントを収集・抽出するPythonパッケージ兼コマンドラインツール。サイトマップやフィードを使った発見、URLのフィルタリングと重複排除、並列処理、本文抽出に対応し、TXT、Markdown、CSV、JSON、HTML、XML、XML-TEI形式へ出力できるとREADMEに記載されている。

## 目的・背景

- 生HTMLから本文などの重要な情報を取り出し、ヘッダーやフッター等の定型要素によるノイズを抑えつつ、精度と再現率のバランスを取ることを目的としている。READMEは抽出性能についてベンチマーク資料も案内しているが、個別環境での性能はここでは確認していない。

## 依存関係

- READMEに具体的な依存パッケージの一覧は記載されていない。

## 実行条件

- Pythonパッケージおよびコマンドラインツールとして提供される。READMEはPython利用、CLI利用、R利用の各ガイドを案内しているが、対応するPython・OSの版や実行環境の詳細は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例ではPythonから `from trafilatura import fetch_url, extract` を読み込み、`fetch_url(URL)` で取得した内容を `extract(...)` に渡して本文を抽出する。`extract(downloaded, output_format="json", with_metadata=True)` とすると、メタデータ付きJSON出力を指定できる。

## 変更履歴

- 2026-12-24: 初回登録
