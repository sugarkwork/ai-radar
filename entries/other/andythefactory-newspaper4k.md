---
name: "Newspaper4k"
genre: "other"
url: "https://github.com/AndyTheFactory/newspaper4k"
repo: "AndyTheFactory/newspaper4k"
stars: 1180
forks: 129
open_issues: 140
size_kb: 26244
language: "Python"
created: "2023-10-22"
updated: "2026-11-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2135795824248721840"]
fetched_at: "2026-12-24T08:46:10.250823+00:00"
---

# Newspaper4k

## 出来ること

- HTMLから記事本文、タイトル、著者、公開日、画像などを抽出し、キーワード生成や要約を行うPythonライブラリです。ニュースサイトのカテゴリ検出や記事URL収集、Google News連携、CLI、JSON・CSV・テキスト形式の出力もREADMEに記載されています。これらはREADMEの説明であり、個別サイトでの抽出結果や品質を独立に検証したものではありません。

## 目的・背景

- READMEによると、更新が止まっていたnewspaper3kから派生し、プロジェクトの継続、新機能の追加、バグ修正を目的に開発されています。newspaper3kのクラスやメソッドを維持し、既存のAPI呼び出しが引き続き動作すると作者は説明しています。

## 依存関係

- Google News連携には `newspaper4k[gnews]` のインストールが必要とREADMEに記載されています。その他の依存関係の全一覧は、添付READMEの範囲では確認できません。

## 実行条件

- README記載の最低要件はPython 3.10以降です。インストール例は `pip install newspaper4k`。サイトから記事を一括取得する例では時間がかかる場合や、対象サイトにIPをブロックされる可能性があるとREADMEが注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install newspaper4k` を実行します。2. Pythonで `import newspaper` を行い、`article = newspaper.article('記事URL')` で記事を取得します。3. `article.text` などから抽出結果を参照できます。CLIを使う場合は、READMEにある `python -m newspaper --url="記事URL" --language=en --output-format=json --output-file=article.json` の形式で実行します。

## 変更履歴

- 2026-12-24: 初回登録
