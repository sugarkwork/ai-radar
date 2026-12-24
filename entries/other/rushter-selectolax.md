---
name: "selectolax"
genre: "other"
url: "https://github.com/rushter/selectolax"
repo: "rushter/selectolax"
license: "MIT"
stars: 1723
language: "Python"
created: "2017-11-26"
updated: "2026-12-23"
forks: 102
open_issues: 4
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 100
size_kb: 737
archived: false
flags: ["unverified"]
risk_notes: "README掲載のベンチマークは作者による記載で、独立した再測定ではありません。対象環境や再現条件の詳細もREADMEの記載範囲では確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:22:16.716998+00:00"
---

# selectolax

## 出来ること

- HTMLを解析し、CSSセレクターで要素を検索してテキスト、属性、HTML、親要素などを取得できます。READMEには通常のCSSセレクターに加え、`:has()` や `:lexbor-contains()` を使う例も掲載されています。

## 目的・背景

- READMEでは、selectolaxをCythonで書かれ、Lexborエンジンを使用する高速なHTML5パーサーと説明しています。README掲載の簡易ベンチマークでは、754ドメインのメインページからタイトル、リンク、スクリプト、metaタグを抽出する条件で、selectolax (Lexbor) は2.39秒と記載されています。この数値はREADMEの報告値です。

## 依存関係

- 通常の導入手順は `pip install selectolax` です。インストール時にコンパイルエラーが出る場合、READMEは `pip install selectolax[cython]` を案内しています。開発版の導入手順では、サブモジュールを含めてcloneし、`requirements_dev.txt` をインストールします。

## 実行条件

- Python環境でpipから導入して利用します。READMEはPythonの対応バージョンやOS別の条件を明記していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install selectolax` で導入し、`from selectolax.lexbor import LexborHTMLParser` を読み込みます。`LexborHTMLParser(html)` でHTMLを解析し、`tree.css_first('h1#title').text()` のようにCSSセレクターで要素を取得できます。

## 変更履歴

- 2026-12-24: 初回登録
