---
name: "Ascaronus/RAG"
genre: "rag"
url: "https://github.com/Ascaronus/RAG"
repo: "Ascaronus/RAG"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-12-01"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9344
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/chrononaut00/status/2137006947664830553"]
fetched_at: "2026-12-27T06:03:06.763905+00:00"
---

# Ascaronus/RAG

## 出来ること

- GitHub、GitLab、各種課題管理・ナレッジベース、ログ、データベース、ローカルファイルなど、設定した情報源を索引化して検索する。REST APIまたはMCPで検索を受け付け、順位付けされた抜粋、元資料の識別子、リンクを返す。意味ベース検索とキーワード検索を組み合わせ、ファイル名・パスも考慮する。回答生成は行わない。

## 目的・背景

- プロジェクトのコード、文書、課題、テスト情報などに分散した技術情報をまとめて検索し、利用者や外部AIアシスタントが必要な文脈を探せるようにする。READMEは検索結果やAI生成の結論が常に正しいとは限らないと説明している。

## 依存関係

- READMEでは検索サービス自体に専用GPU、有料検索API、生成AIモデルは不要とされている。具体的な依存パッケージやサービス構成の詳細は、添付READMEの範囲では確認できない。

## 実行条件

- セルフホストしてPCまたはサーバー上で利用する。READMEはGPU不要と記載している。対応OS、必要なランタイムやバージョン、必要メモリは添付READMEから確認できない。

対応言語: READMEは既定モデルが英語、ロシア語、セルビア語などをサポートすると記載。列挙は限定的で、日本語の対応可否は確認できない。（出典: https://github.com/Ascaronus/RAG）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start本文が添付資料に含まれていないため、具体的な導入コマンドや設定手順は確認できない。概要としては、利用する情報源を環境変数等で設定して索引化し、RESTまたはMCPから検索する。

## 変更履歴

- 2026-12-27: 初回登録
