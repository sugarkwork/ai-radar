---
name: "Viva Recall"
genre: "other"
url: "https://github.com/jacquescogal/viva-recall"
repo: "jacquescogal/viva-recall"
license: "unknown"
stars: 0
language: "TypeScript"
created: "2026-11-22"
updated: "2026-11-30"
forks: 0
open_issues: 0
commits_30d: 84
commit_cadence: "daily"
commits_90d: 100
size_kb: 6190
archived: false
flags: ["unverified"]
risk_notes: "添付READMEにはインストール手順、対応OS、必要な実行環境・依存関係の詳細が含まれていないため不明。ライセンスも不明。README記載の60件での判定結果は作者による報告で、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124858162150809692"]
fetched_at: "2026-12-27T13:32:33.773443+00:00"
---

# Viva Recall

## 出来ること

- 自由記述の回答を、期待する回答から生成したyes/no形式のチェック項目で判定する。判定モデルが各項目の確率を返し、アプリ内のコードが閾値とカードごとのルールから正誤を決める。FSRSで次回復習を予定し、採点への異議申し立てやチェック項目の修正にも対応するとREADMEに記載されている。

## 目的・背景

- READMEでは、毎回LLMに回答全体の正誤を尋ねる方式について、遅く、費用がかかり、再現しにくく、議論しづらいと説明している。チェック項目への判定、コードによる最終判定、FSRSによる復習予定を分ける設計を紹介している。

## 依存関係

- README記載では判定モデルにTypeSafeのJevを使用し、復習予定にFSRSを使用する。カード生成や異議申し立てにはLLMを使用し、READMEは任意のプロバイダーと説明している。具体的な依存パッケージや必要バージョンは添付READMEから確認できない。

## 実行条件

- デスクトップアプリであることはREADMEに記載されている。対応OS、必要なランタイム、導入条件は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された利用の流れは、質問と期待する回答をカードに書き、LLMにyes/noチェック項目を生成させ、学習時に回答を入力して判定を受けるというもの。判定に異議がある場合はappeal agentに申し立てられる。インストールから起動までの手順は添付READMEから確認できない。

## 変更履歴

- 2026-12-27: 初回登録
