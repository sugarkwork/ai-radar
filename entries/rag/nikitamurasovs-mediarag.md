---
name: "MediaRAG"
genre: "rag"
url: "https://github.com/NikitaMurasovs/MediaRAG"
repo: "NikitaMurasovs/MediaRAG"
license: "GPL-3.0"
stars: 9
language: "Python"
created: "2026-08-08"
updated: "2026-08-08"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 35895
archived: false
flags: ["unverified"]
risk_notes: "READMEは個人の研究ワークフローを主目的とし、本番向け製品として保守していないと説明している。バグ修正、サポート、機能要望への対応は限られる可能性がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:34:45.513271+00:00"
---

# MediaRAG

## 出来ること

- READMEでは、設定したRSSソースから記事を取り込み、本文抽出、解析、クリーニング、チャンク化、重複排除、埋め込み、ストーリーのクラスタリング、イベント要約、トピック順位付けを行う構成と説明されている。抽出的なイベント要約にはタイトル、要点、ソースURL、根拠チャンクキーを含め、順位付けは鮮度、記事数、ソースの多様性などの要素を使う。

## 目的・背景

- ローカルで繰り返し実行できるニュース調査ワークフロー向けとして説明されている。READMEは、個人の研究ワークフローを主目的とし、本番向け製品としては保守していないとしている。

## 依存関係

- READMEに記載された処理依存には、記事抽出のNewspaper4k、SentenceTransformers経由のBAAI/bge-large-en-v1.5、SQLite、ベクトル保存用LanceDBがある。任意のReactダッシュボードにはNode.jsとnpmを使う。依存パッケージの全一覧はenvironment.ymlにあるとされるが、添付README本文だけでは全依存の詳細は確認できない。

## 実行条件

- READMEではWindows上のConda環境でテスト済みと記載され、他のPython環境管理ツールは動作する可能性があるものの、テスト対象ではない。環境作成は `conda env create -f environment.yml`、有効化は `conda activate mediarag`。単発のRSS取り込みは `python -m media_rag ingest-once` で実行する。PM2による並列worker実行やReactダッシュボードは任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda env create -f environment.yml` を実行する。2. `conda activate mediarag` で環境を有効にする。3. 必要に応じて `.env.example` を `.env` にコピーしてローカル設定を行う。4. `python -m media_rag ingest-once` でRSS取り込みを一度実行する。

## 変更履歴

- 2026-12-27: 初回登録
