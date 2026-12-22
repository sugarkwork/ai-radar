---
name: "AnyJev"
genre: "agent-framework"
url: "https://github.com/nokia-applied-research/AnyJev"
license: "Apache-2.0"
repo: "nokia-applied-research/AnyJev"
stars: 1745
forks: 193
open_issues: 14
size_kb: 25536
language: "Python"
created: "2026-09-21"
updated: "2026-10-21"
archived: false
commits_30d: 0
commits_90d: 29
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135367434991272407"]
fetched_at: "2026-12-22T17:28:09.501342+00:00"
---

# AnyJev

## 出来ること

- 状態と型付き質問（選択、yes/no、スコア）をモデルに渡し、選択肢ごとの確率を含む判断を得るためのPythonライブラリ。公式READMEでは、Deciderは学習・ラベルなしでオープンな言語モデルに使えると説明されています。Tacitは配布済みモデルを使う別の利用方法として紹介されています。

## 目的・背景

- 公式READMEは、選択肢の並び替えで生じる回答の変化やラベルへの偏りに対処し、モデルの次トークン分布から判断と確率を読む仕組みとして説明しています。

## 依存関係

- READMEには transformers、vLLM、SGLang、Llama.cpp向けバックエンドの例があります。Tacitの例では `pip install "anyjev[hf]"`、クライアント利用では `pip install "anyjev[client]"` が示されています。

## 実行条件

- READMEの例はPythonからの利用です。Tacitの例では `morriszjm/Tacit-9B` を指定し、transformersで利用する方法と、vLLMサーバーを使う方法が記載されています。必要な計算資源や対応OSの詳細は、ここで確認できたREADME本文には示されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Tacitの例では `pip install "anyjev[hf]"` の後、`from anyjev import Tacit`、`Tacit.from_pretrained("morriszjm/Tacit-9B")` でモデルを読み込みます。続けて `decide(state=..., question=..., options=[...])` を呼び、`answer`、`probs`、`route` を参照します。別のオープンモデルを使うDeciderの例では、バックエンドを作成して `Decider(backend)` に渡し、`Question.choice(...)` と `decide(...)` を使います。

## 変更履歴

- 2026-12-22: 初回登録
