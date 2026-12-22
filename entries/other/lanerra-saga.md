---
name: "SAGA 2.0"
genre: "other"
url: "https://github.com/Lanerra/saga"
flags: ["unverified"]
risk_notes: "元投稿の自動矛盾検出について、READMEはレビューが出来事を見落としたり誤った箇所を引用したりする可能性を明記している。検出精度は不明。"
repo: "Lanerra/saga"
stars: 143
forks: 15
open_issues: 1
size_kb: 21037
language: "Python"
created: "2025-05-06"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134561041963200578"]
fetched_at: "2026-12-21T07:01:13.504352+00:00"
---

# SAGA 2.0

## 出来ること

- 構想から物語の計画を作り、登場人物や舞台設定を確認しながら章単位で執筆できる。シーンの再生成、指示による修正、手動編集、段落に紐づくレビュー、別の結末への分岐、Markdown出力に対応するとREADMEは説明している。レビューには見落としや誤引用があり得る。

## 目的・背景

- ローカルモデルを使ったフィクション制作を支援するデスクトップ・CLIツール。書籍ごとにNeo4jのグラフを持ち、人物や記憶から採用済みの文章を参照できる。Ollamaの埋め込みを任意で有効にすると意味による検索が利用できる。

## 依存関係

- Linux版インストーラーはPython、Java、Neo4j Community、デスクトップ環境の依存パッケージを準備する。執筆モデルは別途用意する。インストールにはBash、curl、tar、coreutils、flock、dpkg-deb、Qtの標準的なデスクトップライブラリが必要。

## 実行条件

- Linuxデスクトップ向け。glibcはx86-64で2.34以上、ARM64で2.39以上。インストールに約2 GBの空き容量と、モデル・書籍用の追加容量が必要。書籍にはハードリンクと名前のない一時ファイルを扱えるローカルファイルシステムを使用する。執筆先はJSON Schema対応のOpenAI互換サーバー。本文は選択したモデルサービスへ送信される。キーとパスワードは所有者限定の平文ファイルに保存される。2.0は1.xのデータを移行しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Ollama、LM Studio、llama.cppなどでJSON Schema対応の執筆モデルを起動する。
2. READMEのinstall.shを確認し、Linuxでインストールする。
```bash
curl -fsSLo saga-install.sh https://raw.githubusercontent.com/Lanerra/saga/master/install.sh
less saga-install.sh
bash saga-install.sh
```
3. プロバイダーとサーバーアドレスを設定し、Find modelsまたはモデル名入力後にTest and continueを選ぶ。
4. Check and saveで物語の記憶設定を保存する。
5. New storyで構想を入力し、2章・各2シーンを指定してCreate planを選ぶ。Edit planで設定を調整する。
6. Approve and draftで執筆し、ManuscriptとReviewを確認する。必要ならRevise sceneを使い、Accept chapterで保存する。
7. 続きを執筆し、完成後ExportでMarkdownを保存する。

## 変更履歴

- 2026-12-22: 初回登録
