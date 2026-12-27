---
name: "XERJ"
genre: "rag"
url: "https://github.com/xerj-org/xerj"
flags: ["unverified"]
risk_notes: "298問の評価値や4コアARMでの遅延は投稿者・READMEの報告であり、独立検証は未確認。README抜粋ではQuery-1.5の538msという遅延値を確認できないため、投稿の遅延比較は掲載しない。"
repo: "xerj-org/xerj"
stars: 28025
forks: 1352
open_issues: 77
size_kb: 742390
language: "Rust"
created: "2026-06-30"
updated: "2026-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131552823234150903"]
fetched_at: "2026-12-27T13:54:50.299290+00:00"
---

# XERJ

## 出来ること

- 保存済みの事実をもとに質問を処理し、質問を検索・比較・集計などの短いプログラムに変換して実行する。根拠を出せない場合はUNKNOWN、保存された事実が食い違う場合はCONFLICTを返すとREADMEは説明している。Query-1.5はrc.106からリリースモデルバンドルの既定モデル。

## 目的・背景

- READMEでは、回答文を生成する通常の検索＋LLM方式と異なり、質問から作ったプログラムを保存済み事実に対して実行する方式として紹介されている。事実は事前に保存する必要がある。

## 依存関係

- READMEはQuery-1について、4 CPUコアでオフライン動作し、埋め込み構築やGPUを必要としないと説明している。Query-1.5はリリースモデルバンドルで提供される。

## 実行条件

- README記載のQuery-1.5評価では、凍結後に作成された298問・13資料のテストでQuery-1.5が誤答13件、Query-1が誤答47件。READMEは、質問が対応する集計操作の範囲外の場合や一部のテスト分割ではQuery-1へ回すこと、約115,000件の大規模名前空間で最初の質問が52秒だったことも記載している。これらはREADME内の評価報告で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README抜粋では、具体的な導入・実行コマンドを確認できない。

## 変更履歴

- 2026-12-27: 初回登録
