---
name: "EmbedEval"
genre: "eval"
url: "https://github.com/Ecro/embedeval"
flags: ["unverified"]
risk_notes: "スコアは評価チェックの版に依存する。旧結果にはリポジトリ内の参照解答を読んだ実行が含まれ、隔離実行の結果と比較できない。README内の件数には内訳との不一致があるため、総数の解釈に注意。"
repo: "Ecro/embedeval"
stars: 17
forks: 3
open_issues: 2
size_kb: 8186
language: "Python"
created: "2026-03-23"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 63
commits_90d: 63
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135514734212325497"]
fetched_at: "2026-12-23T07:43:21.187894+00:00"
---

# EmbedEval

## 出来ること

- Zephyr RTOS、ESP-IDF、STM32 HAL、FreeRTOS、Linuxカーネルドライバ、Yoctoを対象に、LLMが暗黙の組み込み知識を使ってコードを生成できるか評価する。割り込み安全性、DMA整列、キャッシュ整合性などを評価項目に含む。

## 目的・背景

- 要件に安全策を明示しない課題で、モデルが組み込み固有の制約を推論できるか調べる。READMEは明示的な指示と暗黙の指示で結果に差があったと報告している。モデル間の比較ではチェック版と実行環境を揃える必要がある。

## 依存関係

- READMEにPython 3.12以上の表記がある。評価には課題に応じてコンパイルや実行テストが使われる。具体的な依存パッケージ一覧は取得範囲では不明。

## 実行条件

- READMEの隔離再実行では、空の作業ディレクトリで claude -p を使用し、ツール、設定、システムプロンプトを無効にしたと説明されている。結果比較は同一チェック版に限定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、コールバック付きDMA転送の実装をモデルに依頼し、キャッシュ操作や同期などの必要条件をプロンプトに列挙せずに評価する。評価方法は docs/METHODOLOGY.md へのリンクを参照。結果を見る際はチェック版、サンプル数、隔離条件を確認する。取得範囲にはインストール・評価起動コマンドの記載はない。

## 変更履歴

- 2026-12-23: 初回登録
