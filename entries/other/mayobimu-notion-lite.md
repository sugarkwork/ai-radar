---
name: "notion-lite"
genre: "other"
url: "https://github.com/mayobimu/notion-lite"
repo: "mayobimu/notion-lite"
stars: 0
forks: 1
open_issues: 0
size_kb: 11
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2136326153711603720"]
fetched_at: "2026-12-25T08:31:05.782641+00:00"
---

# notion-lite

## 出来ること

- Notionの読み取り結果から重複したラッパーを除き、指定列をTSV・Markdown・JSONLに変換するCLI。notion-cliの出力、rows／SQL結果、fetch形式、REST APIのページオブジェクトに対応する。ページ本文の取得、自動ページ送り、RESTの25件超の省略通知には対応しない。

## 目的・背景

- AIに渡す表のトークン量を抑える用途。作者は30行の在庫DBで、notion-cliの出力39,722トークンが全列TSVで3,169、7列指定で1,088になったと報告している。重複を除いたペイロード10,822との比較では、それぞれ70.7%、89.9%の削減。公式MCPの直接出力を使う場合はペイロード基準の数値が参考になるとREADMEは説明する。

## 依存関係

- 本体はPython標準ライブラリのみを使用し、pipでの追加インストールは不要。READMEのnotion-cliは公式Notion製ではなく、一般配布されていない内部ツールと説明されている。JSONファイルからも入力できる。

## 実行条件

- Python 3.10以降。単一のJSON出力を標準入力またはファイルから読む。READMEによると本体はネットワーク通信や書き込みを行わない。非JSON入力は終了コード2。未対応形式の有効なJSONは空出力で終了コード0となるため、出力内容も確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、notion_lite.pyを任意のフォルダに置き、`python3 notion_lite.py --help` でオプションを確認する。保存済みJSONから列を選ぶ場合は `python3 notion_lite.py result.json --fields Title,Status,Due,Owner --format tsv` を実行する。Markdownには `--format md`、行数制限には `--limit 10` を指定する。

## 変更履歴

- 2026-12-25: 初回登録
